## Concept
DivisionLayout은 기본적으로 LinearLayout과 유사합니다. 하지만 LinearLayout은 가로 혹은 세로 한쪽만을 기준으로 하여 view를 배치 할 수 밖에 없는 반면, DivisionLayout은 가로와 세로 모든 방면으로 뷰를 배치할 수 있으며, 이를 가능하게 해 주는 것이 Division 입니다.  
Division은 보이지 않지만(추후 GuildLine을 통해 xml상에서 확인할 수 있도록 할 것입니다.), **특정한 크기와 위치를 가질 수 있습니다**.  
### Division의 생성
Division의 생성은 RelativeLayout의 자식뷰 배치와 유사합니다. 다른점은, Division은 Java 상에서 생성하거나, xml 상에서 DivisionLayout의 속성으로 생성해야 한다는 것입니다.(자식 View의 속성이 아닙니다.)  
```xml
<app.dvkyun.divisionlayout.DivisionLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:create_divisions="
    { name : toolbar, height : wrap },
    { name : main, top : toolbar.bottom, height : wrap }
    "/>
```
위는 xml상에서의 Division 생성 예시입니다. create_divisions 속성을 통해 Json 형식의 String으로 생성합니다. 이때 앞뒤의'['과 ']'은 생략할 수 있습니다. 또한 create_divisions는 create_division_(number)로 아래와 같이 분할 할 수 있습니다.
```xml
app:create_division_1="name : toolbar, height : wrap"
app:create_division_2="name : main, top : toolbar.bottom, height : wrap"
```
이 경우에는 JsonObject형식의 String으로 작성해야 하며 앞뒤의  '{'혹은'}'을 생략할 수 있습니다.
이때 create_division_뒤의 숫자는 단순히 속성의 구분용이며, Division 생성에 영향을 미치지 않습니다.  
  
## Division의 속성
Division 생성시에 Json에 넣을 수 있는 속성값으론 name, top, height, bottom, left, width, right가 있습니다.  
name은 division의 이름이며 반드시 필수적으로 들어가야 합니다. 이때 name에 공백("")혹은 parent 및 p를 지정할 수 없습니다.(이유는 후술합니다.) height와 width은 각각 높이와 넓이의 크기, top bottom left right는 division이 **부모(DivisionLayout)** 에서 각 위치가 얼만큼 떨어져 있는가를 나타냅니다.  
name을 제외한 모든값은 필수값은 아니며, 이 값들을 지정하지 않으면 division은 항상 지닐수 있는 최대 height와 width를 배정받습니다.
### 비율 지정
name을 제외한 모든 속성에는 공통적으로 Float값이 들어 갈 수 있습니다. 이는 Division의 크기를 DivisionLayout의 특징인 **비율**로 지정할 수 있게 해줍니다.
```xml
app:create_division_1="name : div, top : 1.5 , height : 10 , bottom : 1, left : 2, width : 5, right : 1.8"
```
위 속성으로 지정한 division은 아래 그림의 노란 영역만큼 지정됩니다.(실제 division의 모습은 보이지 않으며, 노란 영역과 가이드라인은 예시를 위해 표시한 것입니다.)
<img src=""></img>
하지만 속성값이 상당히 길어 사용하기 불편할 수 있습니다. 따라서 각 속성의 첫글자만으로 속성을 지정할 수 있습니다. 또한 가시성을 위해 스페이스를 컴마 다음에만 사용할 것을 권장합니다.
```xml
app:create_division_1="n:div, t:1.5, h:10, b:1, l:2, w:5, r:1.8"
```
### 직접 지정
또한 name을 제외한 각 속성들은 크기를 직접적으로 지정할 수 있습니다.(dp 혹은 px)
```xml
app:create_division_1="n:div, t:200dp, b:200dp, l:2, w:5, r:1.8"
```
<img src=""></img>
위 속성에서, top과 bottom 값을 지정했지만 height 값을 지정하지 않은 것을 볼 수 있습니다. height와 width은 각 top, left같이 요소의 외부값이 직접적으로 지정되었을 때, 자동으로 지닐 수 있는 가장 큰 넓이를 할당합니다. 하지만 비율 지정은 반드시 height혹은 width값을 지정해야 합니다.
### 상대 지정
top, bottom, left, right 속성은 다른 division에게서 상대적으로 지정 받을 수 있습니다.
```xml
app:create_division_1="n:toolbar, h:wrap"
app:create_division_2="n:main, t:toolbar.bottom, h:wrap"
```
위 속성에서, main division의 top은 toolbar division의 bottom과 같아집니다. 이와 같이 (division 이름).위치속성 의 형태로 top bottom left rignt의 위치를 지정할 수 있습니다. 이 때 주의해야할 것은, **가로 속성은 가로끼리, 세로 속성은 세로끼리**만 묶인다는 것입니다.   
예를들어, 위 예시에서 main의 top에는 toolbar의 top 혹은 bottom을 지정할 수 있지만, left 혹은 right를 지정할 수 없습니다.  
division 생성시 속성을 축약할 수 있는것과 마찬가지로, (division 이름).위치속성 에서 위치속성의 앞글자만 따서 축약할 수 있습니다.
```xml
app:create_division_1="n:toolbar, h:wrap"
app:create_division_2="n:main, t:toolbar.b, h:wrap"
```
상대 지정은 height와 width에는 사용할 수 없습니다.
### division의 wrap_content
대신 height와 width에는 wrap_content의 기능을 하는 "wrap" 이 있습니다. division의 height와 width은 자신이 할당 받을 수 있는 최대 영역을 가지는 것(match)를 기본으로 합니다.  
"wrap"은 division에 포함된 자식 뷰(멤버라고 칭합니다.) 의 wrap_content나, dp 지정 같은 고정적 크기만큼(멤버 배치 참조) division의 height와 width을 지정합니다.
```xml
<app.dvkyun.divisionlayout.DivisionLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:create_division_1="n:toolbar, h:wrap"
    app:create_division_2="n:main, t:toolbar.b, h:wrap">
    <Button
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="back"
        android:id="@+id/back"
        app:vertical_div="toolbar"
        app:horizontal_div="toolbar"
        app:div_member_left="0.1"
        app:div_member_width="2"/>
    <TextView
        android:layout_width="0dp"
        android:layout_height="match_parent"
        android:text="Logo"
        android:gravity="center"
        app:vertical_div="toolbar"
        app:horizontal_div="toolbar"
        app:div_member_left="1"
        app:div_member_width="6"/>
    <Button
        android:layout_width="0dp"
        android:layout_height="match_parent"
        android:text="menu"
        app:vertical_div="toolbar"
        app:horizontal_div="toolbar"
        app:div_member_left="1"
        app:div_member_width="1.5"
        app:div_member_right="0.1"/>
    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:gravity="center"
        app:vertical_div="main"
        android:text="hi"/>
</app.dvkyun.divisionlayout.DivisionLayout>
```
<img src=""></img>
자세한 사항은 demo를 통해 숙지하시길 바랍니다.