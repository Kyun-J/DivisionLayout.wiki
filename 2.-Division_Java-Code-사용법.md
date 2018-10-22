## Java code에서의 Division 사용
DivisionLayout은 Division을 Java code 상에서 제어할 수 있는 여러 공용 함수를 지니고 있으며, Division class를 통해 Division의 생성 및 속성 지정을 할 수 있습니다.
### DivisionLayout의 public 함수 
DivisionLayout에는 다음의 Public 함수들이 있습니다.  
```java
public Division getDivision(String name)
```
getDivision은 해당 입력받은 이름을 가진 Division 객체를 반환합니다. 해당하는 이름의 객체가 없을 경우, Null을 반환합니다.  
notifyDivisionChanged()를 호출하면, 반환받은 Division객체의 변경사항을 적용할 수 있습니다.
```java
public Collection<Division> getAllDivision()
```
getAllDivision은 현재 생성되어있는 모든 Division 객체들을 Collection 형태로 반환합니다.  
notifyDivisionChanged()를 호출하면, 반환받은 Division객체의 변경사항을 적용할 수 있습니다.
```java
public void setDivision(Division division)
```
setDivision은 같은이름의 Division이 있을 경우 수정, 없을 경우 새로 생성합니다.   
이 함수는 실행 된 후, Layout을 다시 그립니다.
```java
public void setAllDivision(Iterable<Division> list)
```
setAllDivision은 입력받은 Division List의 Division들을 추가 혹은 수정합니다.  
이 함수는 실행 된 후, Layout을 다시 그립니다.
```java
public void removeDivision(String name)
```
removeDivision은 입력받은 이름의 Division을 삭제합니다. 하지만 자식 뷰가 해당 Division에 속해있을 경우, Division은 기본 설정으로 자동 생성되므로, 이 함수는 결국 Division의 속성을 삭제하는 역할을 합니다.  
이 함수는 실행 된 후, Layout을 다시 그립니다.
```java
public void removeDivisions(Iterable<Division> list)
```
removeDivisions는 입력받은 list의 Division들을 삭제합니다. 하지만 자식 뷰가 해당 Division에 속해있을 경우, Division은 기본 설정으로 자동 생성되므로, 이 함수는 결국 Division의 속성을 삭제하는 역할을 합니다.  
이 함수는 실행 된 후, Layout을 다시 그립니다.
```java
public void addDivision(Division division)
```
addDivision은 하나의 Division을 DivisionLayout에 추가하거나 수정합니다. 이 함수는 setDivision과 다르게 Layout을 다시 그리지 않습니다.    
변경사항을 적용하기 위해선 notifyDivisionChanged()를 호출해야 합니다.
```java
public void addDivisions(Iterable<Division> list)
```
addDivision은 Division list들을 DivisionLayout에 추가하거나 수정하빈다. 이 함수는 setAllDivision과 다르게 Layout을 다시 그리지 않습니다.  
변경사항을 적용하기 위해선 notifyDivisionChanged()를 호출해야 합니다.
```java
public void notifyDivisionChanged()
```
notifyDivisionChanged는 getDivision, getAllDivision, addDivision, addDivisions 로 받거나 추가한 Division들을 적용시킵니다.  
set이나 remove 함수들을 호출할 필요 없이, 호출했던 Division객체의 변경사항을 자동으로 DivisionLayout에 추가합니다.
### Division 객체 사용법
Division 객체를 사용해 Division을 생성하고 속성을 지정 할 수 있습니다.  
실제 적용 사항은 Division_개념 및 xml사용법을 참고해 주세요.
Division 생성시에는 반드시 name 생성자가 필요합니다. 또한 left, top, right, bottom, height, width 속성이 Object 형태로 존재합니다.  
left, top, right, bottom에 Number형식을 삽입하면, 비율 지정 방식으로 동작합니다.  
또한 "100dp", "10px" 같은 dp 혹은 px를 붙인 String을 삽입하면, 직접 지정 방식으로 동작합니다.   
마지막으로 다른 객체의 position을 삽입하면, 상대 지정 방식으로 동작합니다.
```java
Division div = new Division("div1"); //division 생성
Division div2 = new Division("div2");
div.setLeft(1F); //비율 지정
div.setTop("100dp"); //직접 지정
div.setRight(div2.getLeftPosition()); //상대 지정
```
height, width 속성에 Number 형식을 삽입하면, 비율 지정 방식으로 동작하며.  
"100dp", "10px" 같은 dp 혹은 px를 붙인 String을 삽입하면, 직접 지정 방식으로 동작하고.
Division.WRAP를 삽입하면 wrap_content모드로 동작합니다.
```java
div.setHeight(2); //비율 지정
div.setHeight("20dp"); //직접 지정
div.setWidth(Division.WRAP); //wrap_content
```

