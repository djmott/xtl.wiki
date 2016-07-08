There are a few patterns in wide-spread employ across the TMP library landscape and it's worth recognizing them. Here are a few of the more common patterns/idioms with examples.

### Curiously Recurring Template Pattern
This one looks odd at first glance and seems that it shouldn't compile. Here's a common use care with STL:
```{.cpp}
struct MyStruct : std::enable_shared_from_this<MyStruct> ...
```
The MyStruct passes itself as a parameter to specialize std::enable_shared_from_this before the definition is complete. It doesn't look like it will compile but it does. This pattern is often used to give the base class visibility into the subclasses, something that cannot be easily done in classic OO.

### Parameterized Base Class
This one also appears curious at first:
```{.cpp}
template <typename _BaseT> struct MyStruct : _BaseT ...
```
MyStruct is a template that subclasses it's template parameter. 