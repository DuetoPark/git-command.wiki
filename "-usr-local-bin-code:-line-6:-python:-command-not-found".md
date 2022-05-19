## 💩 원인

> 2주 전에 이 문제로 골머리를 앓았다.  
맥OS를 업데이트 한 후로 code editor가 제대로 동작하지 않았다.  
일단 code editor를 vim으로 변경 후에 어찌저찌 사용하고 있었는데, 불편해서 다시 써치를 해봤다.
> 

맥OS가 업데이트 되면서, 더이상 파이톤2를 지원하지 않기 때문이다.

## 🚽 해결

nano code로 코드를 변경해줬다.

### 방법

1. ~에서 `cd /usr/local/bin`
2. `nano code`
3. change `python` => `python3` on the following line

```
- function realpath() { python -c ...
+ function realpath() { python3 -c ...
```

4. `code .` 가 문제없이 돌아가는지 확인

### 자료 출처

[https://trungk18.com/experience/bin-code-line-6-python-command-not-found/](https://trungk18.com/experience/bin-code-line-6-python-command-not-found/)