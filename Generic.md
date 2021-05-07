
# 泛型
## 1.1 泛型入门
### 1.1.1 编译时不检查类型导致异常
```java
public class ListErr {
    public static void main(String[] args) {
        // 使用泛型可以避免将不同对象丢入同一集合引发的异常
        List<String> list = new ArrayList<>();
        list.add("a");
        list.add("b");
        list.add("1");
        /*
         * list.add(1);
         * Integer类型不能转换为String类型
         * 因为此处代码而引发异常(String) ele).length()
         * */
        list.forEach(ele -> System.out.println(((String) ele).length()));
    }
}
```
![](blob:https://pic.gimhoy.com/c2f77306-76cd-448c-853b-665fb4c300ca)

