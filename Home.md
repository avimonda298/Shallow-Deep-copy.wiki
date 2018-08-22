Welcome to the Shallow-Deep-copy wiki!

MyString(const MyString obj) – Here if we pass Class object "obj' to copy constructor as value(not reference), compiler will start creating a copy of "obj" and to create a copy of the object, copy constructor would be called again and it would create an infinite loop and program will go in deadlock state.



MyString(MyString &obj) – the parameter "obj" should not get modified while copying.

So here the interesting part is compiler doesn’t allow to create you a constructor without const reference.
