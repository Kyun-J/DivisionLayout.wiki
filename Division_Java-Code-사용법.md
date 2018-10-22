### Java code에서의 Division 사용
DivisionLayout은 Division을 Java code 상에서 제어할 수 있는 여러 공용 함수를 지니고 있으며, Division class를 통해 Division의 생성 및 속성 지정을 할 수 있습니다.  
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
getDivision, getAllDivision, addDivision, addDivisions 로 받거나 추가한 Division들을 적용시킵니다.  
set이나 remove 함수들을 호출할 필요 없이, 호출했던 Division객체의 변경사항을 자동으로 DivisionLayout에 추가합니다.
