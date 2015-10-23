# Loading Layout 설정
Uni에선 onLoad를 수행하고 있는 동안 Loading View를 띄울수 있습니다.<br>
직접 만든 layout.xml을 view로 사용하기 때문에 다양한 loading 화면을 연출할수 있습니다.<br>
또한 UpdateEvent를 지원하여 Progress등 표현이 쉽게 가능합니다.

![alpha view](https://github.com/JaeWoongOh/Uni/blob/master/screenshot/loading_1.gif)<br>

Build()시 아래와 같은 옵션을 설정해주면 됩니다.
```java
setLoadLayout(int R_layout_id, UpdateListener updateListener)
```

<br>
## setLoadLayout
두개의 매개변수를 받는데 R_layout_id은 Loading시 띄워줄 layout.xml이고<br>
UpdateListener는 layout의 초기화나 update를 할때 이벤트를 처리할수 있습니다.<br>
이벤트를 처리할 내용이 없다면 null을 넣으면 됩니다.

>build시
```java
Viewer.build(LoginViewer.class, this)
	.setLoadLayout(R.layout.loading, null)
	.change(R.id.frame);
```

