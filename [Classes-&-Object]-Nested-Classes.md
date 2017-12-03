- Một class có thể được đặt bên trong một class khác
```
class Outer {
   private val bar: Int = 1
   class Nested {
      fun foo() = 2
   }
}
val demo = Outer.Nested().foo() // == 2
```

### Inner class
- Một class có thể được đánh dấu với từ khóa **inner** có thể truy cập tới biến của outer class.
- Inner class có thể reference tới các biến của OuterClass
```
class Outer {
   private val bar: Int = 1
   inner class Inner {
      fun foo() = bar
   }
}
val demo = Outer().Inner().foo() // == 1

```

### Anonymous inner classes
Thể hiện của Anonymous inner class được tạo ra bằng cách sử dụng _object expression_

```
window.addMouseListener(object: MouseAdapter() {
   override fun mouseClicked(e: MouseEvent) {
      // ...
   }
   override fun mouseEntered(e: MouseEvent) {
      // ...
   }
})
```
- Nếu Object là một thể hiện của một func Java interface, bạn có thể sử dụng lambda expression prefix với kiểu của interface