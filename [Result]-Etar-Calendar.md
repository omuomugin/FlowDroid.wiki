# Information
```
github : https://github.com/Etar-Group/Etar-Calendar
google play : https://play.google.com/store/apps/details?id=ws.xsoh.etar
install : 10,000+
version : 1.0.13
LOC : 
--------------------------------------------------------------------------------
Language                      files          blank        comment           code
--------------------------------------------------------------------------------
Java                            292          10730          28321          80211
C++                               8            174            197            918
C/C++ Header                     10            136            265            404
Python                            2             47             15            132
--------------------------------------------------------------------------------
SUM:                            312          11087          28798          81665
--------------------------------------------------------------------------------
```

# Result
## With Meta
```
Nullability Number : 871, 884, 876
正解 : 
誤検出 : 
memory consumption : (3294.425904, 3387.289016, 3323.9478) 
平均解析時間 : (939.245355384, 1250.727355093, 1116.435737517)
pre analysis解析時間 : (3.243839651 + 8.137197152, 3.2232852260000002 + 9.162360218, 3.200107414 + 8.07787148800000)
```

## Without Meta
```
Nullability Number : 875, 874, 888
正解 : 
誤検出 : 
memory consumption : (3329.987448, 3329.768992, 3380.837704)
withとの比較の検出漏れ : 
解析時間 : (991.62170399, 1065.10155212, 1126.739201683)
```

この規模では、
`[Service Thread] WARN soot.jimple.infoflow.memory.FlowDroidMemoryWatcher - Running out of memory, solvers terminated`
`[Service Thread] INFO soot.jimple.infoflow.memory.MemoryWarningSystem - Triggering memory warning at 2654 MB (2654 MB in tenured gen)...`

が出てしまう