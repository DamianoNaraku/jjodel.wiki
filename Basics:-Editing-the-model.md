# Tutorial video
[![Tutorial video](https://i9.ytimg.com/vi_webp/EbQBu_Ysp7E/mqdefault.webp?time=1619440800000&sqp=CKDpmoQG&rs=AOn4CLAFeQlpxOdJoUtDwFkuXBMHmQ7t8g)](https://youtu.be/EbQBu_Ysp7E)\
[Link](https://youtu.be/EbQBu_Ysp7E)

# Access the model section
By default jodel starts with the metamodel graph selected.\
Right below the topbar there are 2 tabs that allows to switch from meta-modelling editor context to the modelling editor.\
![accessing the model](https://raw.githubusercontent.com/DamianoNaraku/jodel-wiki/main/basics/m1/changing%20model.jpg)\
The brighter circled tab is the one selected.


# Defining a model
In jodel you cannot start a model without having a meta-model defined and conformity is mandatorily and automatically ensured.

## From scratch or external source
Similarly to [how a meta-model is made](https://github.com/DamianoNaraku/jjodel/wiki/Basics:-Editing-the-metamodel#creating-or-importing-a-whole-model), navigate to the topbar and select (Model -> Import -> Model -> ...)
Creating objects is also the same as creating a classifier in M2

# Editing the model
To force conformity, you cannot change attribute names or other properties inherited from the meta-model.\
You can only change attribute or reference values (while observing the constraints defined by M2) and create new instances of the classes already defined by M2.

## Creating an object
On the left sidebar you can create an instance of a M2-defined class by clicking their label.\
You will see the result in the graph at coordinates {x: 0, y:0}

## Editing the values

### Attribute values
Objects have a input next to the type description, you can write the value as text but be warned that any input entered is validated to adapt at the attribute's type.


Example 1: If an attribute is typed as `int`, and the user inputs the string `"15days"`, jodel will try to extract a number from that string resulting in `15` as the final value, regardless of the fact it was `"15 days"` or `"15 years"`.


Example 2: If an attribute is typed as `byte` and the user attempts to write the value `"-500"`, that is a value that cannot fit in a single byte, so the value is converted to nearest acceptable value, and the final value will be `-128`

_A yellow warning message will be displayed every time an invalid user input is automatically fixed._

#### Attribute upperbound
If the attribute have multiple values, they can be inserted in **JSON array** notation.\
IF an attribute is typed as **string** and have **upperbound = 2**, and the user tries to input the values `['first', 'second', 'third']` the resulting values will be `['first', 'second']` with `'third'` being dropped as it would exceed the upperbound.


Be warned that attributes with **upperbound = 1** do not require JSON notation (nor quotes if is typed as **string**), and any input is treated as a **single** value, eventually auto-fixed with the rules previously described.



### Reference values
To manage the values of a reference open the context-menù and go to `References`\
![editing m1 references](https://raw.githubusercontent.com/DamianoNaraku/jodel-wiki/main/basics/m1/ref-change-m1.jpg)\
Since in the meta-model we put an upperbound of 3 to the relationship "house", but none is set yet, the menù will display 3 empty placeholders.


You can initialize a relationship in the following ways:
1. By clicking on one of the 3 slots currently labeled as `Empty`.
2. By clicking on the button `Select first empty` (same as clicking the first `Empty`-labeled slot).
3. By optionally entering an index in the input just above the slots on the left, and clicking `Select by index`.
4. By clicking the button with at the right margin of the reference, this will behave like the `Select first empty` option of the context-menù

Once a relationship is started you can confirm the target like you [set up an extend in m2](https://github.com/DamianoNaraku/jjodel/wiki/Basics:-Editing-the-metamodel#for-reference-in-m1-or-alternative-mode-for-m2)

A reference pending for a target can be undone by pressing `ESC` or by clicking again on the arrow button at the right margin of the reference.

_Since the number of the available relationship slots is related to the upperbound, it is impossible to exceed it._

_If a reference have `-1` as upperbound (unlimited) and all displayed slots are filled, the `Select first empty` option will create a new empty slot and use it to host the value of the new reference._


#### Changing a reference target
Either by dragging the edge you 
[change an extend relationship in m2](https://github.com/DamianoNaraku/jjodel/wiki/Basics:-Editing-the-metamodel#for-reference-in-m1-or-alternative-mode-for-m2) or like you [set the values of a m1-relationship from scratch](https://github.com/DamianoNaraku/jjodel/wiki/Basics:-Editing-the-model,-coevolution#reference-values) but selecting a non-`empty` slot with method _1._ or _3._

#### Removing a reference target
Like you [delete an extend relationship](https://github.com/DamianoNaraku/jjodel/wiki/Basics:-Editing-the-metamodel#deleting-a-reference-value-or-a-extend-relationship) or by using the red "X" button next to the relationship slot in the context-menu.

