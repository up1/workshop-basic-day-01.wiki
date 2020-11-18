## Step 1 :: Original
```
public String say2(int input) {
        String result = "";
        if(input % 3 == 0) {
            result += "Fizz";
        }
        if(input % 5 == 0) {
            result += "Buzz";
        }
        if("".equals(result)) {
            result = String.valueOf(input);
        }
        return result;
}
```

## Step 2 :: Extract logic of  Fizz

Before
```
if(input % 3 == 0) {
     result += "Fizz";
}
```

After
```
FizzRule fizz = new FizzRule();
if(fizz.check(input)) {
     return fizz.say()
}
```

FizzRule.java
```
class FizzRule {
    public boolean check(int input) {
      return input%3 == 0;
    }
    public String say() {
      return "Fizz";
    }
}
```
