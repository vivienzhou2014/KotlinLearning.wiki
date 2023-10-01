# Variables

`fun main(){`
    `println()`

### val: read-only
### type inference: if it is obvious what type it is, we don't need to specify the type
    `val firstName: String = "Rahul"`
    `val firstName = "Rahul"`

### var: readable and writeable
    `var weight = 160`

    `var myVariable: Double = 2.5`
    `var myVariable: Boolean = false`
`}`

# Operators
``fun main(){``
    ``val s1 = "Call me"``
    ``val s2 = "maybe"``
    ``val combined = s1 + s2//an example of binary operator``
    ``println(combined)``
    ``val n1 = 9``
    ``val n2 = 4``
    ``val result = n1 / n2``
    ``println(result)``
``}``

# Strings
`fun main(){`
    `val myString = "KOTLIN"`

    `println(myString[0])//K`
    `println(myString[1])//O`

    `println(myString.isEmpty())//false`
    `println(myString.length)//6`
    `println(myString.substring(2, 4))//TL(2,3 included, go up to but not include 4)`

    `println("The string is $myString")//use dollar sign to interpret value of variable -> "The string is KOTLIN"`
`}`

# Conditionals
`fun main(){`
    `val examScore = 88`
    `if(examScore > 70){`
        `println("you passed!")`
    `}else{`
        `println("you failed!")`
    `}`
`}`

# Collections
`fun main(){`
    `val names = listOf("Ali","Maya","Chen")//immutable, can not add or remove element from list`
    `println(names[2])//Chen`

    `val mutableNames = mutablelistOf("Ali","Maya","Chen")//mutable now, but all element must be the same type`
    `mutableNames.add("Dan")`

    `//val names = listOf<String>("Ali","Maya","Chen")->we can specify to remind us the type of the list`
`}`

#For loops
`fun main(){`
    `val mutableNames = mutablelistOf<String>("Ali","Maya","Chen")`
    `for(name in names){`
        `println(name)//Ali Maya Chen`
    `}`

    `for(i in 1..5){`
        `println(i)//1 2 3 4 5`
    `}`

    `for(i in 1 until 5){`
        `println(i)//1 2 3 4`
    `}`
`}`

# Functions
`fun myFunction(){`
    `println("hello")`
`}`

`fun nameFunction(name: String){`
    `println("hello, $name")`
`}`

`private fun namePrivateFunction(name: String){//can't be access from other classes or files`
    `println("hello, $name")`
`}`

`fun main(){`
    `myFunction()//hello`
    `nameFunction("Judy")//hello, Judy`
`}`

# Nullability
`fun main(){`
    `//val instagramBio : String? = null //adding ? so that the variable is allowed to have null value, so now instagramBio is a nullable string`
    `### we can't call any method on something that is null`
    `val instagramBio : String? = "flower"`
    `if(instagramBio != null){`
        `println(instagramBio.toUpperCase())//FLOWER`
    `}`
    `### a short cut for this if statement`
    `println(instagramBio?.toUpperCase())//FLOWER`
`}`
