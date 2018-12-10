https://github.com/secure-software-engineering/FlowDroid/issues/104

```
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    String str = SOURCEMETHOD();
    dummyMethod1(str);
}

void dummyMethod1(String str){
    dummyMethod2(str); 
}

void dummyMethod2(String str){
   // do something
}
```

And it does not seem to propagate to dummyMethod2() and only reports sink for dummyMethod1().
Is this expected behavior? or is there any options to enable this?

Related Issue
https://github.com/secure-software-engineering/FlowDroid/issues/19