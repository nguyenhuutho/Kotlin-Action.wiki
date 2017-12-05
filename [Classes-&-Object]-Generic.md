- Giống như Java, Kotlin có thể có nhiều type parameters
```
      class Box<T>(t: T) {
          var value = t
      }
```



- Để tạo một instance cho 1 class, ta cần cung cấp type arguments:
```
      val box: Box<Int> = Box<Int>(1)
```
- Nhưng các type params có thể được suy ra
```
   val box = Box(1) // 1 has type Int, so the compiler figures out that we are talking about Box<Int>
```

### Sự thay đổi

- Một trong những phần khó nhất của hệ thống các type trong Java là các loại kí tự đại diện. Và Kotlin sẽ không có cái đó. Thay vào đó nó sẽ có 2 loại khác nhau: declaration-site variance và tye projections.

- Đầu tiên hãy suy nghĩ xem tại sao Java cần các kí tự đại diện (willcard) ===> Sử dụng để tăng tính linh hoạt của API
- Generic type trong Java là bất biến, nghĩa là ```List<String>``` không thể là subtype của ```List<Object>```. Tại sao như thế nhẩy? Nếu List không bất biến, thì nó chả khác mẹ gì so với Arrays, khi đấy nó sẽ gây ra lỗi khi compile

```
      // Java
      List<String> strs = new ArrayList<String>();
      List<Object> objs = strs; // !!! The cause of the upcoming problem sits here. Java prohibits this!
      objs.add(1); // Here we put an Integer into a list of Strings
      String s = strs.get(0); // !!! ClassCastException: Cannot cast Integer to String
```
Đó là lý do tại sao Java cấm những thứ như vậy để đảm bảo an toàn lúc runtime. Nhưng có vài ẩn ý, ví dụ: hãy để ý đến phương thức ```addAll()``` ở ```Collection``` interface:
```
      // Java
      interface Collection<E> ... {
      void addAll(Collection<E> items);
      }
```
Nhưng trong trường hợp thì k thể thực hiện được:
```
      // Java
      void copyAll(Collection<Object> to, Collection<String> from) {
         to.addAll(from); // !!! Would not compile with the naive declaration of addAll:
      // Collection<String> is not a subtype of Collection<Object>
}
```
Đó là lý do tại sao willcard thực sự của phương thức ```addAll()``` như này:
```
      // Java
      interface Collection<E> ... {
      void addAll(Collection<? extends E> items);
      }
```

- Cái **willcard type args ** ```? extends E``` chỉ ra rằng method chấp nhận một tập hợp là subtype của E, chứ không phải chính E. Điều này làm chúng ta có thể _read_ E's từ items (các phần tử của tập hợp này là các thể hiện của E) nhưng không thể _write_ vào items chúng ta không biết loại Object nào tuân theo một lớp E chưa biết. Trái lại, ta có : ```Collection<String>``` là một subtype của ``` Collection<? extends Object>```. Những từ khóa thông minh sẽ giúp willcard giới hạn sự mở rộng và làm cho type có thể biến đổi.

- Chìa khóa để hiểu tại sao công việc này lại đơn giản hơn: Nếu bạn chỉ lấy items từ một collection, rồi sử dụng một collection của ```String``` và đọc ```Object``` từ nó thì Ok. Ngược lại, nếu bạn chỉ có thể putItems vào trong collection, nó cũng Ok để lấy một collection của ```Object``` và put ```String``` vào đó: trong Java chúng ta có ``` List<? super String>``` là một **subtype** của ```List<Object>```

- Joshua Bloch gọi những đối tượng bạn chỉ **read** từ **Producers**, và những đối tượng bạn chỉ **write** từ **Comsumers**. Anh ấy khuyên rằng: _"Để tăng tối đa tính linh hoạt, sử dung willcard type cho input params đại diện cho producers hoặc comsumers"_, và nhớ rằng: _**PECS stands for Producer-Extends, Consumer-Super**_

** Note: Nếu bạn sử dụng producer-object, nghĩa là ```List<? extends Foo>``` ===> bạn không cho phép gọi ```add()``` hoặc ```set()```, nhưng nó không có nghĩa là object **immutable**, ví dụ: không gì có thể cản được bạn gọi ```clear()``` để remove toàn bộ các item trong list, vì ```clear()``` không nhật vào bất cứ tham số nào

#### Khai báo variance

- Giả sử ta có một generic interface ```Source<T>``` nó k có bất cứ method nào nhận vào params là kiểu T, chỉ có method return ra T
```
// Java
      interface Source<T> {
         T nextT();
      }
```
Rồi sau đó, Nó muốn lưu trữ vào các biến instance của ```Source<String>``` vào trong ```Source<Object>``` - không có method nào để gọi. Nhưng Java k biết điều này, và vẫn cấm sử dung nó:
```
// Java
      void demo(Source<String> strs) {
            Source<Object> objects = strs; // !!! Not allowed in Java
            // ...
      }
```
