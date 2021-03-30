# **UpdateEra**의 기타 파일들

이 문서는 *UpdateEra*에서 사용되는 `.conf`, `.srs`, `.simplesrs` 이외의 파일들에 대해 다루고 있습니다.

## RIChain

`RIChain`은 여러 개의 `srs` 또는 `simplesrs` 파일을 순차적으로 적용시켜 텍스트 변환 기능을 작동시킬 수 있도록 하는 파일입니다.  

> sample.RIChain
```
aaa.srs
bbb.simplesrs
ccc.srs
```

위와 같은 `RIChain` 파일을 적용해 텍스트 변환 기능을 작동시킬 경우, aaa.srs => bbb.simplesrs => ccc.srs의 순서대로 텍스트 변환이 적용됩니다.