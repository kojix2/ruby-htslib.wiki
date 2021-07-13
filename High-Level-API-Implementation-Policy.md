## High level API Implementation Policy

* HighLevelClass
  * attributes
    * @ffi_struct or @pointer
      * has one FFI::Struct or FFI::Pointer that best represents the concept.
    * @header
      * Other instance variables should be pure ruby object.
  * methods
    * `struct`
      * return @ffi_struct
    * `to_ptr`
      * return @ffi_struct.to_ptr or @pointer #=> FFI::Pointer