```mermaid
classDiagram
Hts <|-- Bam
Hts <|-- Bcf
Hts <|-- Tbx
LibHTS <.. Hts
LibHTS <.. Bam
LibHTS <.. Bcf
LibHTS <.. Tbx
LibHTS <.. Faidx
LibHTS <.. `Bam::Header`
LibHTS <.. `Bcf::Header`
LibHTS <.. `Bam::Record`
LibHTS <.. `Bcf::Record`
Bam o-- `Bam::Header`
Bam o-- `Bam::Record`
Bcf o-- `Bcf::Header`
Bcf o-- `Bcf::Record`
`Bam::Header` o-- `Bam::HeaderRecord`
`Bcf::Header` o-- `Bcf::HeaderRecord`
`Bam::Record` o-- Flag
`Bam::Record` o-- Cigar
`Bam::Record` o-- Aux
`Bcf::Record` o-- Info
`Bcf::Record` o-- Format
class Bam{
  +@hts_file : FFI::Struct
  each()
}
class Bcf{
  +@hts_file : FFI::Struct
  each()
}
class Tbx{
  +@hts_file : FFI::Struct
}
class Faidx{
  +@fai
}

```