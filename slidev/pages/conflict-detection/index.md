# 競合検知（1/4）

<div flex="~ col" box-border app-content-container>

1.マルチワイルドカードを持つ全てのパターンと比較する<br /><br />

<div grid="~ cols-2 gap-4" h-full overflow-hidden>
<div text-sm h-full overflow-hidden class="paragraph-m-0">

<div h-24>

例. 登録対象のパターンが何であれ

-> `multis`に登録されている<span text-color-red font-bold>全パターン（P3）</span>と競合チェックを行う

</div>

```go {1-5}{maxHeight: '210px'}
    // Our simple indexing scheme doesn't try to prune multi patterns; assume
    // any of them can match the argument.
    if err := apply(idx.multis); err != nil {
    	return err
    }
    if pat.lastSegment().s == "/" {
    	// All paths that a dollar pattern matches end in a slash; no paths that
    	// an ordinary pattern matches do. So only other dollar or multi
    	// patterns can conflict with a dollar pattern. Furthermore, conflicting
    	// dollar patterns must have the {$} in the same position.
    	return apply(idx.segments[routingIndexKey{s: "/", pos: len(pat.segments) - 1}])
    }
```

<div text-2xs>

cf. https://github.com/golang/go/blob/go1.22.1/src/net/http/routing_index.go#L57

</div>
</div>

<div h-full overflow-hidden>
<img alt="index" src="/img/index1.png" mx-auto object-contain h-full w-full />
</div>

</div>
</div>

---

# 競合検知（2/4）

<div flex="~ col" box-border app-content-container>

2.末尾ドルの場合は,同じ位置に末尾ドルを持つパターンと比較する<br /><br />

<div grid="~ cols-2 gap-4" h-full overflow-hidden>
<div text-sm h-full overflow-hidden class="paragraph-m-0">

<div h-24>

例. `GET /users/{$}` を登録する場合

-> <span text-color-red font-bold>1番目にドル（`/`）を持つパターン（P4）</span>と競合チェックを行う

</div>

```go {1-7}{maxHeight: '210px'}
    if pat.lastSegment().s == "/" {
    	// All paths that a dollar pattern matches end in a slash; no paths that
    	// an ordinary pattern matches do. So only other dollar or multi
    	// patterns can conflict with a dollar pattern. Furthermore, conflicting
    	// dollar patterns must have the {$} in the same position.
    	return apply(idx.segments[routingIndexKey{s: "/", pos: len(pat.segments) - 1}])
    }
    // For ordinary and multi patterns, the only conflicts can be with a multi,
    // or a pattern that has the same literal or a wildcard at some literal
    // position.
    // We could intersect all the possible matches at each position, but we
    // do something simpler: we find the position with the fewest patterns.
```

<div text-2xs>

cf. https://github.com/golang/go/blob/go1.22.1/src/net/http/routing_index.go#L57

</div>
</div>

<div h-full overflow-hidden>
<img alt="index" src="/img/index2.png" mx-auto object-contain h-full w-full />
</div>

</div>
</div>

---

# 競合検知（3/4）

<div flex="~ col" box-border app-content-container>

3.登録対象のリテラルセグメントと同じ位置に「同名のセグメント名もしくはワイルドカード」を持つ  
パターンをインデックスから取得し,最も数が少ないパターン群と比較する

<div grid="~ cols-2 gap-4" h-full overflow-hidden>
<div text-sm h-full overflow-hidden class="paragraph-m-0">

<div h-24>

例. `GET /posts/latest/{categories}` を登録する場合  
-> <span text-color-red font-bold>2個のパターン（P1, P2）</span>と競合チェックを行う

<div text-xs>

- 0番目が `posts` or `""` のパターン　 -> 3個（P1, P2, P4）
- 1番目が `latest` or `""` のパターン　-> 2個（P1, P2）

</div>

</div>

```go {all}{maxHeight: '210px'}
    // For ordinary and multi patterns, the only conflicts can be with a multi,
    // or a pattern that has the same literal or a wildcard at some literal
    // position.
    // We could intersect all the possible matches at each position, but we
    // do something simpler: we find the position with the fewest patterns.
    var lmin, wmin []*pattern
    min := math.MaxInt
    hasLit := false
    for i, seg := range pat.segments {
    	if seg.multi {
    		break
    	}
    	if !seg.wild {
    		hasLit = true
    		lpats := idx.segments[routingIndexKey{s: seg.s, pos: i}]
    		wpats := idx.segments[routingIndexKey{s: "", pos: i}]
    		if sum := len(lpats) + len(wpats); sum < min {
    			lmin = lpats
    			wmin = wpats
    			min = sum
    		}
    	}
    }
    if hasLit {
    	apply(lmin)
    	apply(wmin)
    	return err
    }
```

<div text-2xs>

cf. https://github.com/golang/go/blob/go1.22.1/src/net/http/routing_index.go#L57

</div>
</div>

<div h-full overflow-hidden>
<img alt="index" src="/img/index3.png" mx-auto object-contain h-full w-full />
</div>

</div>
</div>

---

# 競合検知（4/4）

<div flex="~ col" box-border app-content-container>

4.ここまで競合チェックが行われていない場合は,全てのセグメントパターンと比較する  
（ワイルドカードのみで構成される場合が該当）

<div grid="~ cols-2 gap-4" h-full overflow-hidden>
<div text-sm h-full overflow-hidden class="paragraph-m-0">

<div h-24>

例. `GET /${resource}/${id}` を登録する場合

-> `segments`に登録されている<span text-color-red font-bold>全パターン</span>と競合チェックを行う

</div>

```go {1-5}{maxHeight: '210px'}
    // This pattern is all wildcards.
    // Check it against everything.
    for _, pats := range idx.segments {
    	apply(pats)
    }
    return err
```

<div text-2xs>

cf. https://github.com/golang/go/blob/go1.22.1/src/net/http/routing_index.go#L57

</div>
</div>

<div h-full overflow-hidden>
<img alt="index" src="/img/index4.png" mx-auto object-contain h-full w-full />
</div>

</div>
</div>
