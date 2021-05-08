## TreeSet 

### 练习：

<img src="https://gitee.com/whitesixln/pic-go-picture/raw/master/img/image-20210507223059870.png" alt="1" style="zoom:60%;" />



### 代码：

###### 	MyDate类：

```java
public class MyDate {
    private String year;
    private String month;
    private String day;
    public MyDate(String year, String month, String day) {
        this.year = year;
        this.month = month;
        this.day = day;
    }
    @Override
    public String toString() {
        return "MyDate{" +
                "year='" + year + '\'' +
                ", month='" + month + '\'' +
                ", day='" + day + '\'' +
                '}';
    }
    public MyDate() {
    }
    public String getYear() {
        return year;
    }
    public void setYear(String year) {
        this.year = year;
    }
    public String getMonth() {
        return month;
    }
    public void setMonth(String month) {
        this.month = month;
    }
    public String getDay() {
        return day;
    }
    public void setDay(String day) {
        this.day = day;
    }
}
```

##### 	①使Employee实现Comparable接口，按name排序：

```java
public class Employee implements Comparable{
    private String name;
    private int age;
    private MyDate birthday;
    public Employee() {
    }
    public Employee(String name, int age, MyDate birthday) {
        this.name = name;
        this.age = age;
        this.birthday = birthday;
    }
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    public int getAge() {
        return age;
    }
    public void setAge(int age) {
        this.age = age;
    }
    public MyDate getBirthday() {
        return birthday;
    }
    public void setBirthday(MyDate birthday) {
        this.birthday = birthday;
    }
    @Override
    public String toString() {
        return "Employee{" +
                "name='" + name + '\'' +
                ", age=" + age +
                ", birthday=" + birthday +
                '}';
    }
    @Override
    public int compareTo(Object o) {
        if (o instanceof Employee){
            var obj=(Employee) o;
            return -obj.name.compareTo(this.name);
            }else {
            System.out.println("Error!");
            return 0;
        }
    }
}

// 按name排序（通过Employee实现Comparable类）
public class Test {
    public static void main(String[] args) {
        TreeSet<Employee> employees=new TreeSet<>();
        Employee e1=new Employee("AAA",20,new MyDate("2000年","12月","02日"));
        Employee e2=new Employee("CCC",21,new MyDate("2001年","8月","03日"));
        Employee e3=new Employee("EEE",18,new MyDate("2003年","11月","05日"));
        Employee e4=new Employee("DDD",19,new MyDate("1999年","9月","18日"));
        Employee e5=new Employee("BBB",23,new MyDate("1997年","10月","19日"));
        System.out.println("按name排序（通过Employee实现Comparable类）：");
        employees.add(e1);
        employees.add(e2);
        employees.add(e3);
        employees.add(e4);
        employees.add(e5);
        for (var e:employees
             ) {
            System.out.println(e);
        }
    }
}

```

##### 	②传入一个comparator，按日期排序：

```java
// 传入一个comparator，按日期排序：
public class Test2 {
    public static void main(String[] args) {
        Comparator comparator = (o1, o2) -> {
            if (o1 == o2) {
                return 0;
            } else {
                if (o1 instanceof Employee && o2 instanceof Employee) {
                    var obj1 = (Employee) o1;
                    var obj2 = (Employee) o2;
                    var year1 = obj1.getBirthday().getYear();
                    var year2 = obj2.getBirthday().getYear();
                    var month1 = obj1.getBirthday().getMonth();
                    var month2 = obj1.getBirthday().getMonth();
                    var day1 = obj1.getBirthday().getDay();
                    var day2 = obj2.getBirthday().getDay();

                    return !year1.equals(year2) ? year1.compareTo(year2) :
                            (!month1.equals(month2) ? month1.compareTo(month2) :
                                    -(!day1.equals(day2) ? -day1.compareTo(day2) : 0));
                } else {
                    System.out.println("类型不匹配！");
                    return 0;
                }
            }
        };
        TreeSet<Employee> employees = new TreeSet<>(comparator);
        Employee e1 = new Employee("AAA", 21, new MyDate("2000年", "9月", "02日"));
        Employee e2 = new Employee("CCC", 21, new MyDate("2000年", "8月", "03日"));
        Employee e3 = new Employee("EEE", 18, new MyDate("2003年", "11月", "05日"));
        Employee e4 = new Employee("DDD", 24, new MyDate("1997年", "10月", "18日"));
        Employee e5 = new Employee("BBB", 24, new MyDate("1997年", "10月", "19日"));
        System.out.println("按生日日期排序（通过传入comparator）：");
        employees.add(e1);
        employees.add(e2);
        employees.add(e3);
        employees.add(e4);
        employees.add(e5);
        for (var e : employees
        ) {
            System.out.println(e);
        }
    }
}
```

