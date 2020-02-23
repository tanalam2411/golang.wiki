##### Understanding Go Interfaces

- Definition: In object-oriented programming, a protocol or an interface is a common means for unrelated objects to `communicate` with each other.
  - The goal of an interface is to define the rules of a conversation.

- In Go types can be broadly categorized into two different types:
  - concrete types - e.g., int{8, 16, 32,64}, float, structs, slices, arrays. Explains what's the layout in memory of that type.
    - Behaviour attached to data through methods: 
      ```go
        type Number int
        
        func (n Number) Positive() bool {
            return n > 0
        }
      ```

  - abstract types - there is only one abstract type in go, i.e. `interface`.
    - It describes behaviour instead of layout in memory.
    - It tells what you can do using it, instead of how.
      ```go
        type Positiver interface {
            Positive()
        }
      ```    

    - Here, we have not passed number, so any concrete type that implements `Positive` method is of type `Positiver`.
    - Two interfaces:
    ```go
	type Reader interface {
		Read(b []byte) (int, error)
	}

	type Writer interface {
		Write(b []byte) (int, error)
	}
    ```
    - So our interfaces are sets of those concrete types:
        - `io.Writer`: {*gzip.Writer, }
        - `io.Reader`: {*strings.Reader, }
        - `io.ReadWriter`: {*os.File, }
    - Union of interfaces:
    ```go
	type ReadWriter interface {
		Reader    // or Read(b []byte) (int, error)
		Writer    // or Write(b []byte) (int, error)
	}
    ```

- Why do we use interfaces?
  - writing generic algorithms
  - hiding implementation details
  - providing interception points

- **The bigger the interface the weaker the abstraction.**
  - If the functions defined within the interface is of concrete type, then the abstraction becomes weaker.

- Abstract Data Types:




-----
[ref](https://www.youtube.com/watch?v=F4wUrj6pmSI)

