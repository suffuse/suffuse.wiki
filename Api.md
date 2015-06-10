# API sketchpad.

```scala
// Left unspecified here:
//   ReadWrite: some interface to reading/writing bytes.

final case class Name(value: String)
final case class Path(value: String)

sealed trait Vfile
final case class Dir(names: Set[Name]) extends Vfile
final case class Data(rw: ReadWrite)   extends Vfile
final case class Link(target: Path)    extends Vfile
final case object None                 extends Vfile

trait Universe {
  type Path
  trait Filesystem {
    def apply(path: Path): Vfile
    def attr[A: Key])(file: Vfile): A
  }
}
```
