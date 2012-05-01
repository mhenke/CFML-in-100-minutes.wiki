[Previous Structures](structures) --- [Next Nothingness & Null](nothingness)

***

<a name="conditionals" >
## 9. Conditionals
</a>

Conditional statements evaluate to ```true``` or ```false``` only. The most common conditional operators are ```==``` (equal), ```!=``` (not equal), ```>``` (greater than), ```>=``` (greater than or equal to), ```<``` (less than), and ```<=``` (less than or equal to). You can also define the operators as abbreviations: ```EQ```, ```NEQ```, ```GT```, ```GTE```, ```LT```, and ```LTE```. You can **only** use the abbreviations when using tags. 

Some instructions return a ```true``` or ```false```, so they're used in conditional statements, for example, "IsArray" which is "true" only when the variable is an "array". Structures have an instruction named ```StructKeyExists``` which returns "true" if a key is present in a structure.

Also integers can be evaluated as ```true``` or ```false```. In ColdFusion, 0 (zero) is false and any other integers are true.

```cfm 
<cfif 1> I am true so will show</cfif>

<cfif -4>I am true so will show</cfif>

<cfif 1>I am true so will show</cfif>

<cfif 4>I am true so will show</cfif>

<cfif 0>I am false so will not show</cfif>
```

<a name="if" >
### 9. 1. If, Else If, & Else
</a>
Why do we have conditional statements? Most often its to control conditional instructions, especially ```if``` / ```else if``` / ```else``` structures. Lets write an example by adding a method to our **PersonalChef** class:

#### Tag Syntax

```cfm
<cffunction name = "water_boiling" returnType = "component">
 <cfargument name = "minutes" type = "numeric" required = "yes">

 <cfif (arguments.minutes LT 7)>
  <cfset this.status = "The water is not boiling yet." />
 
 <cfelseif (arguments.minutes EQ 7)> 
  <cfset this.status = "It's just barely boiling." />
 
 <cfelseif (arguments.minutes EQ 8)>
  <cfset this.status = "It's boiling!" />
 
 <cfelse>
  <cfset this.status = "Hot! Hot! Hot!" /> 
 
 </cfif>
 
 <cfreturn this />
</cffunction>
```

#### Script Syntax

```cfm
public component function water_boiling(numeric minutes){
 if (arguments.minutes < 7) 
  this.status = "The water is not boiling yet.";
 
 else if (arguments.minutes == 7) 
  this.status = "It's just barely boiling.";
 
 else if (arguments.minutes == 8)
  this.status = "It's boiling!";
 
 else 
  this.status = "Hot! Hot! Hot!";
 
 return this;
}
```

Try this example using *5*, *7*, *8* and *9* for the values of *minutes*.

* When the *minutes* is 5, here is how the execution goes: Is it *true* that 5 is less than 7? Yes, it is, so print out the line *The water is not boiling yet.*.

* When the *minutes* is 7, it goes like this: Is it *true* that 7 is less than 7? No. Next, is it *true* that 7 is equal to 7? Yes, it is, so print out the line *It's just barely boiling*.

* When the *minutes* is 8, it goes like this: Is it *true* that 8 is less than 7? No. Next, is it *true* that 8 is equal to 7? No. Next, is it *true* that 8 is equal to 8? Yes, it is, so print out the line *It's boiling!*.

Lastly, when total is 9, it goes:" Is it "true" that 9 is less than 7?

No. Next, is it ```true``` that 9 is equal to 7? No. Next, is it ```true``` that 9 is equal to 8? No. Since none of those are true, execute the ```else``` and print the line ```Hot! Hot! Hot!```.

An ```if``` block has:

*   One ```if``` statement whose instructions are executed only if the
    statement is true
*   Zero or more ```else if``` statements whose instructions are executed
    only if the statement is true
*   Zero or one ```else``` statement whose instructions are executed if no
    ```if``` nor ```else if``` statements were true

Only *one* section of the ```if``` / ```else if``` / ```else``` structure can have its instructions run. If the ```if``` is ```true```, for instance, CFML will never look at the ```else if```. Once one block executes, that’s it.

<a name="loop" >
### 9. 2. Looping
</a>
Another time we use conditional statements is when we want to repeat a set of instructions. Try out this simple example by adding it to your _PersonalChef.cfc_:

#### Tag Syntax

```cfm
<cffunction name = "countdown" returnType = "component">
 <cfargument name = "counter" type = "numeric">
 <cfset this.timer = "" />
 <cfloop condition = "#arguments.counter# GT 0">
  <cfset this.timer &= "The counter is #arguments.counter#.<br />" />
  <cfset arguments.counter-- />
 </cfloop>
 <cfreturn this />
</cffunction>
```

#### Script Syntax

```cfm
public component function countdown (numeric counter){
 this.timer = "";
 while (arguments.counter GT 0) { 
  this.timer &= "The counter is #arguments.counter#.<br />";
  arguments.counter--;
 }
 return this;
}
```

See how that works? The ```counter``` starts out as whatever parameter we
pass in. The ```while``` instruction evaluates the conditional statement
```arguments.counter GT 0``` and finds that yes, the counter is greater than
zero. Since the condition is true, execute the instructions inside the
loop. First print out **The counter is #arguments.counter#** then take
the value of ```arguments.counter``` and subtract one from it. Next, we overwrite the previous value of ```arguments.counter``` with the new value. Then the loop goes back to the
```condition``` / ```while``` statement. Is it still true? If so, print the line
and subtract one again. Keep repeating until the condition is false.

You can also combine conditional statements using logical operators. The
most common are known as "logical and" and "logical or". In CFML you can
write a "logical and" with either the word "and" or with double
ampersands like this: ```&&```. You can write a "logical or" with the word
```or``` or with double pipes like this: ```||```. For each operation, the
symbolic representation ( ```&&``` and ```||``` ) is more common.

The #1 mistake people encounter when writing conditional statements is
the difference between ```=``` and ```==```.

*   ```=``` is an *assignment*. It means "take what's on the right side and
    stick it into whatever is on the left side" (or its *telling* not
    *asking*.)
*   ```==``` is a *question*. It means "is the thing on the right equal to
    the thing on the left" (or its *asking* not *telling*.)

***

[Previous Structures](structures) --- [Next Nothingness & Null](nothingness)