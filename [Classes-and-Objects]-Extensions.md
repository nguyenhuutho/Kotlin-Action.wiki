- Kotlin cung cấp khả năng mở rộng các function của một class mà không cần phải extends lại class đó
- Điều này được thực hiện qua các khai báo đặc biệt gọi là _Extension_
- Kotlin support _extension function_ và _extension properties_


### Extension function
- Để khai báo một _extension func_, ta cần _prefix_ là tên của class cần mở rộng(ví dụ: mở rộng Button là prefix là Button)
Đoạn code mẫu này thêm func _swap_ vào _MutableList<Int>_ :

```
         fun MutableList<Int>.swap(index1: Int, index2: Int) {
            val tmp = this[index1] // 'this' corresponds to the list
            this[index1] = this[index2]
            this[index2] = tmp
         }
```




- Từ khóa _this_ trong func swap tương ứng với kiểu Object nhận được(ví dụ: prefix là Button, thì _this_ đại diện cho class Button đó)
- Từ bây giờ tao có thể gọi func swap ở bất cứ đối tượng MutableList<Int> nào:
```
         val l = mutableListOf(1, 2, 3)
         l.swap(0, 2) // 'this' inside 'swap()' will hold the value of 'l'
```


- Tất nhiên là chúng ta có thể tạo Generic cho func swap rồi:
```
      fun <T> MutableList<T>.swap(index1: Int, index2: Int) {
         val tmp = this[index1] // 'this' corresponds to the list
         this[index1] = this[index2]
         this[index2] = tmp
      }
```



> Extensions are resolved statically
- Extension không thực sự modify classes mà nó extends
- Bạn định nghĩa một extension, bạn không insert new member vào class đó, nó chỉ đơn thuần tạo ra một fun mới được gọi sau dấu chấm bởi cái Type mà nó được extends
- Phải **nhấn mạnh** rằng, extension function là static
- Extension func chỉ phụ thuộc vào Type mà nó extends (class mà nó được gọi từ đó ra), chứ kp kết quả khi run

```
      open class C
      class D: C()
      fun C.foo() = "c"
      fun D.foo() = "d"
      fun printFoo(c: C) {
         println(c.foo())
      }
      printFoo(D())

=========> print "c", vì extension func được gọi chỉ phụ thuộc vào kiểu khai báo của C
```


- Nếu một class có một member function và một extension function có cùng kiểu trả về, cùng tên, cùng tham số, thì member function luôn _win_

```
      class C {
         fun foo() { println("member") }
         }
         fun C.foo() { println("extension") 
      }
   ===> gọi c.foo() luôn luôn in ra "member"
```


### Nullable Receiver
CHú ý là Extensions có thể định nghĩa kiểu nhận về là nullable,nghĩa là extension cũng có thể gọi từ những đối tượng bị null, có thể check trong body là ```this == null```. Điều này cho phép bạn gọi toString() trong Kotlin mà méo bao giờ cần check null

```
      fun Any?.toString(): String {
         if (this == null) return "null"
         // after the null check, 'this' is autocast to a non-null type, so the toString() below
         // resolves to the member function of the Any class
         return toString()
      }
```


### Extension Properties
- Tương tự như func, Kotlin support extension properties

```
      val <T> List<T>.lastIndex: Int
      get() = size - 1
```

- Kotlin không thực sự thêm members vào class đó, vì vậy nó không cho phép init trưc tiếp cho properties. Hành động của chúng chỉ có thể được định nghĩa rõ ràng cho getters/ setters. Ví dụ:
```
      val Foo.bar = 1 // error: initializers are not allowed for extension properties
```


### Companion Object Extensions
-Nếu một class có một Company Object, Bạn cũng có thể định nghĩa Extension cho Company Object
```
      class MyClass {
         companion object { } // will be called "Companion"
         }
         fun MyClass.Companion.foo() {
         // ...
      }
```


### Scope of Extensions
- Hầu hết chúng ta khai báo extension ở top-level, trực tiếp dưới _package_
```
      package foo.bar
      fun Baz.goo() { ... }
```

- Để sử dụng extension bên ngoài package, ta phải import nơi mà nó được gọi:
```
      package com.example.usage
      import foo.bar.goo // importing all extensions by name "goo"
      // or
      import foo.bar.* // importing everything from "foo.bar"
      fun usage(baz: Baz) {
         baz.goo()
      )
```

### Declaring Extensions as Members
- Bên trong class, bạn có thể khai báo Extension cho một class khác

// updating...

### Motivation

// updating...