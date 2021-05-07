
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
![](https://dss1.bdstatic.com/70cFuXSh_Q1YnxGkpoWK1HF6hhy/it/u=2471826223,1654648024&fm=26&gp=0.jpg)

