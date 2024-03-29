## BEHAVIOR CLARIFICATION

Regardless of length, `line_brkr.py` will always remove any newlines within a Text Displayable before inserting new ones. Furthermore, `line_brkr.py` will trim any extra *unescaped* whitespace *wherever it exists* [because](https://www.renpy.org/doc/html/text.html#escape-characters) "Ren'Py script text collapses adjacent whitespace into a single space character," so any *unescaped* whitespace will be removed from the text since it is redundant. Look at the example under the [-t or --text-length](https://github.com/dkillinger/renpy-line-brkr/wiki/Optional-Flags#-t-or---text-length) flag to see this behavior in action.

## Character Length Flags
### `-t` or `--text-length`
*"set max length of text (in characters) before breaking line"*

The `-t` or `--text-length` flag requires one argument; an integer/whole number. This flag is the bread and butter of `line_brkr.py` as this flag lets the user set the maximum length of characters that `line_brkr.py` will allow before it inserts a newline into any desired Text Displayable text. To use this flag properly, the argument provided must be a non-negative whole number (0 -> ∞) else `line_brkr.py` will raise an `Exception`.

There are two types of values you can pass into `line_brkr.py` with the `-t` flag:
    
* `0` (DEFAULT VALUE): passing in 0 with the `-t` flag tells `line_brkr.py` that the Text Displayable text should remain unbroken. This means that any newlines within a Text Displayable will be *removed*.

    For example, this Text Displayable:
    ```
    show text "  Lorem ipsum\ndolor     sit \n amet"
    pause
    ```
    Will look like this after a run of `line_brkr.py` where the text length is `0`.
    ```
    show text "Lorem ipsum dolor sit amet"
    pause
    ```

* `n` (where `n` is any whole number greater than `0`): passing in `n` with the `-t` flag tells `line_brkr.py` that a newline will be inserted into the Text Displayable text when the text length exceeds `n` characters.

    For example, writing this command:
    ```
    python line_brkr.py -r script.rpy -w newscript.rpy -t 20
    ```
    Tells `line_brkr.py` to begin breaking lines when the line exceeds `20` characters Therefore, this Text Displayable:
    ```
    show text "Lorem ipsum\ndolor     sit \n amet"
    pause
    ```
    Will become this after the program is done running:
    ```
    show text "Lorem ipsum dolor sit\namet"
    pause
    ```

### `-d` or `--data-length`
*"set max length of interpolated data (in characters)"*

The `-d` or `--data-length` flag requires one argument; a floating-point/decimal number. Ren'Py allows developers to [Interpolate Data](https://www.renpy.org/doc/html/text.html#interpolating-data) within their text. Because this data can have varying lengths, it is the responsibility of the user of `line_brkr.py` to specify what that length is. Thus, the `-d` or `--data-length` is used to define that length for `line_brkr.py`. To use this flag properly, the argument provided must be a floating-point number (-1.0 -> ∞) else `line_brkr.py` will raise an `Exception`.

There are three types of values you can pass into `line_brkr.py` with the `-d` flag:

* `-1`: passing in -1 with the `-d` flag tells `line_brkr.py` that the Text Displayable data has the same length as the max text length. In other words , every block of interpolated data that `line_brkr.py` handles will be isolated on its own line.

For example, writing this command:
```
python line_brkr.py -r script.rpy -w newscript.rpy -t 10 -d -1
```
Tells `line_brkr.py` that any interpolated data in any Text Displayable within `script.rpy` is ten characters long, and that we want to break text after it exceeds ten characters. Therefore, this 

* `0` (DEFAULT VALUE): passing in 0 with the `-d` flag tells `line_brkr.py` that the Text Displayable data has no length. This means that every block of interpolated data that `line_brkr.py` handles will have a length of 0.

For example, writing this command:
```
python line_brkr.py -r script.rpy -w newscript.rpy -t 10
```

For example, writing this command:
```
python line_brkr.py -r script.rpy -w newscript.rpy
```
Tells `line_brkr.py` that any interpolated data in any Text Displayable within `script.rpy` has no length (the default mode), and that we want to break text after it exceeds ten characters.

Whereas, writing this command:
```
python line_brkr.py -r script.rpy -w newscript.rpy -t 20
```
Tells `line_brkr.py` to begin breaking lines when the line exceeds 20 characters for all Text Displayable within `script.rpy`.

<br>

## File Line Flags