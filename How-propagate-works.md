## Target Code
```
/**
  * Propagates the flow further down the exploded super graph.
  *
  * @param sourceVal          the source value of the propagated summary edge
  * @param target             the target statement
  * @param targetVal          the target value at the target statement
  * @param relatedCallSite    for call and return flows the related call statement,
  *                           <code>null</code> otherwise (this value is not used within this
  *                           implementation but may be useful for subclasses of
  *                           {@link IFDSSolver})
  * @param isUnbalancedReturn <code>true</code> if this edge is propagating an unbalanced return
  *                           (this value is not used within this implementation but may be
  *                           useful for subclasses of {@link IFDSSolver})
*/
propagate(D sourceVal, N target, D targetVal,
            /* deliberately exposed to clients */ N relatedCallSite,
            /* deliberately exposed to clients */ boolean isUnbalancedReturn)
```

## CallSites
1. 
```
sourceVal : zero(null_type) <+length> | >>
target : $r2 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>()
targetVal : zero(null_type) <+length> | >>
```

2. 
```
sourceVal : zero(null_type) <+length> | >>
target : $r4 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>()
targetVal : zero(null_type) <+length> | >>
```

3. 
```
sourceVal : zero(null_type) <+length> | >>
target : specialinvoke $r0.<omuomugin.io.exprmentsandbox.MainActivity: void dummyPrint5(java.lang.String)>($r4)
targetVal : $r4(java.lang.String) * <+length> | >>
```

4. 
```
sourceVal : zero(null_type) <+length> | >>
target : specialinvoke $r0.<omuomugin.io.exprmentsandbox.MainActivity: void dummyPrint6(java.lang.String)>($r4)
targetVal : $r4(java.lang.String) * <+length> | >>
```

5. 
```
sourceVal : zero(null_type) <+length> | >>
target : return
targetVal : return
```