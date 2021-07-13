## High level API

* HighClass
  * attributes
    * @ffi_struct <- main struct #=> FFI::Struct or something
    * @aaa <- # Pure Ruby class

  * `struct` return @ffi_struct
  * `to_ptr` return @ffi_struct.to_ptr #=> FFI::Pointer