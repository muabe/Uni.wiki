# Loading Layout 설정
Uni에선 onLoad를 수행하고 있는 동안 Loading View를 띄울수 있습니다.<br>
Build(), 또는 reBuild()함수 호출시 아래와 같은 옵션을 설정해주면 됩니다.
```java
setLoadLayout(int R_layout_id, UpdateListener updateListener)
```
두개의 매개변수를 받는데 R_layout_id은 Loading시 띄워줄 layout.xml이고<br>
UpdateListener는 layout의 초기화나 update를 할때 이벤트를 처리할수 있습니다.<br>
이벤트를 처리할 내용이 없다면 null을 넣으면 됩니다.
```java
Viewer.build(LoginViewer.class, this)
	.setAsync(true)
	.setLoadLayout(R.layout.loading, null)
	.change(R.id.frame);
```

<br>

