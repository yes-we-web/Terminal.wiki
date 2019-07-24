# _**What is the alias**_

:one: 
-----

**Aliases** are used to create shortcuts for commands.

So with aliases a command that repeated every day or extremely long can be retained by everyone creating his own keyword to retain it more easily and especially save time.

## _**Creation of the alias**_

:two: 
-----

Therefore it is possible to make our aliases in *two hidden* files which is in our personal file:

- In the `.bashrc` file just after the line "some more ls aliases"

- Or in a file that we create (my file is called `.aliases`). It's important to create your own alias file so you do not overload the `.bashrc` file.

There is an alternative solution to create an alias,with a **provisional alias**, that I will present to you just after.

No matter where you create your alias, the form remains the same, namely : 
```
alias name_of_your_alias='order your alias'
```

:bowtie: **Tips** It is also possible to use *double quotation* marks : :bowtie:  
```
alias name_of_your_alias="order your alias"
```

:bangbang: *Warning* :bangbang: There is no space between the name of the alias, the sign "=" and the order

### _**How to use them**_

:three: 
-------

So that your alias can work after adding in the files `.bashrc` or `.aliases`, it is necessary to leave terminal and to restart it, or to enter the command : 
```
source ~ / .bashrc
```

You can find many **aliases** on the internet, which you can reuse and change the name to your own sauce.

To do this you have to go to your alias folder and then create an alias, for example:
```
alias upd = 'sudo apt update'
```

then you have to type in a terminal simply:
```
upd
```

:bowtie: **Tips** This command is used to update the list of existing packages. :bowtie: 

One can also cumulate the aliases. For example :
```
alias upd = 'sudo apt update'

alias upg = 'sudo apt upgrade'

alias maj = 'upd && upg'
```
So we enter in the terminal : 
```
maj
```

:bowtie: **Tips** This will reload the list of packages before updating. :bowtie: 

if you want to see all the aliases that we could do, just type:
```
alias
```

We can also add temporary **aliases**, for this we just have to type as if we were on his alias file but in the terminal, for example:
```
alias maj = 'upd && upg'
```

until you close your terminal, you can use this command:
```
maj
```
Finally to remove the alias of the current session of the terminal, simply enter:
```
unalias my_alias
```

To resume the example, above:
```
unalias maj
```

I hope that this little introduction to aliases will have served you.

Antoine Goncalves.

:wave: :wave: 
