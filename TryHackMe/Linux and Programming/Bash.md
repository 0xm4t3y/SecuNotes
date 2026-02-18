 $#programming
# Information

script language and base-shell of unux-like os-es. runs from terminal. can be useful for automatizing. basically every linux command runs with a bash script. we can also set a value with the = 
![[Pasted image 20230903211246.png]]

we can debug our code by running "bash -x ./file.sh"
or we can debug only a short piece of our code, by setting that piece inbetween "set -x" and "set +x"
![[Pasted image 20230903211759.png]]

if we set an **+** symbol we will get back the code we have just executed in the script
![[Pasted image 20230903212206.png]]

if we sat a variable, we can get it back in like an echo as well
![[Pasted image 20230903212424.png]]

if we give a variable as a number and echo it, it will give back the output we sat by running the script. **./asd.sh Mate**. or we can set the 2nd number as well, in this case, the secoundly entered number will be shown
![[Pasted image 20230903212830.png]]

we can use the read parameter, by that, we can get the promt and set the variable
![[Pasted image 20230903213601.png]]

We can get the filename (the 1st argument) by setting **$0**, after that the $1 will be the name etc. 
``` bash
echo "Enter your name, age and job "
read name age job
echo "Your biograpy datas are $name, $age and $job"
```
we can echo out the index by setting the number of it inbetween "", {} and [] 

``` bash
transport=('car' 'train' 'bike' 'bus')
echo "${transport[1]}"
```
will give the train output
we can also use **@** to see all arguments, if we set it to the index request line, we will see car train bike and bus as the output

we can also remove a value by using **unset** command, then the sat value, then the index number
```bash
transport=('car' 'train' 'bike' 'bus')
unset transport[1]
```
this will remove the train(the index, not the value!)
we can overwrite the index with another value, using =
**transport[1]='trainride'**
the output will be then car trainride bike bus

 

here is a list of the most-common operators
![[Pasted image 20230903231854.png]]

if we run this script with the "guessme" argument
![[Pasted image 20230903233200.png]]
the output will be they are equal then, in case of other arguments, the statement will not be true, so the output will be they are not equal

# THE EPIC BASH PROGRAM
``` bash
#!/bin/bash

echo "Write your age"

read age

if [[ "$age" < 18 ]]; then
echo "You can be my waifu!"
else
	echo "You can legally be my waifu!"
fi
```
