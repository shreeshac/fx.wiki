```
//https://play.golang.org/p/OR04k5Q-F3d
package main

import (
	"fmt"
	"reflect"
)
type Emp struct{
	FxObjConfig string `fx:"Entity"`
	Name string
}

type Dept struct{
	Name string
}

type EmpController struct {
	FxObjConfig string `fx:"RestController"`
	RequestMappings string `fx:"/hello=sayhi"`
}

type EmpService interface{
	Employee() Emp
	Department() Dept
}

var tagName = "fx"

func main() {

	emp := Emp{"Entity","emp1"}

	fmt.Println("Hello, playground", emp)

	t := reflect.TypeOf(emp)
	// Iterate over all available fields and read the tag value
	for i := 0; i < t.NumField(); i++ {
		// Get the field, returns https://golang.org/pkg/reflect/#StructField
		field := t.Field(i)

		// Get the field tag value
		tag := field.Tag.Get(tagName)

		fmt.Printf("%d. %v (%v), tag: '%v'\n", i+1, field.Name, field.Type.Name(), tag)
	}
	
	fmt.Println("Reading controller tags")
	t = reflect.TypeOf(EmpController{})
	// Iterate over all available fields and read the tag value
	for i := 0; i < t.NumField(); i++ {
		// Get the field, returns https://golang.org/pkg/reflect/#StructField
		field := t.Field(i)

		// Get the field tag value
		tag := field.Tag.Get(tagName)

		fmt.Printf("%d. %v (%v), tag: '%v'\n", i+1, field.Name, field.Type.Name(), tag)
	}
}

```