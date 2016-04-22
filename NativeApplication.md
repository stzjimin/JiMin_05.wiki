#NativeApplication
ANE작업을 하게되면 결국 네이티브쪽의 신호를 받아야하는 문제가 생깁니다.  
이 때 air에서는 NativeApplication이라는 훌륭한 클래스를 지원해주기에 마음에 듭니다.  
```
NativeApplication.nativeApplication.addEventListener(KeyboardEvent.KEY_DOWN, onClciBackButton);
```  
이런식으로 네이티브쪽의 키보드신호에 맞춰서 리스너를 추가하는것도 가능하고!! air는 확실히 지원해주는게 많은듯합니다.  