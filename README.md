# MATLAB-Guide
A Full notes for MATLAB
# Operators and Special Characters

| Symbol / Command | Meaning |
|---|---|
| `+ - * / ^` | Mathematical operators |
| `.* ./ .^` | Elementwise operators |
| `pi` | 3.14159... |
| `NaN` | Not a Number |
| `Inf` | Infinity |
| `[ ]` | Create a matrix |
| `x = [1, 2; 8, 10]` | Create a matrix with 2 rows and 2 columns |
| `( )` | Index into matrix |
| `x(1, 2) = 2` | Access or assign an element in a matrix |
| Order precedence | Determines the order in which operations are performed |
| `...` | Line continuation |
| `,` | Separate lines or elements of a matrix |
| `;` | Denote a new line and suppress output |
| `%` | Comment |
| `'` | Transpose matrix |
| `' '` | Define character |
| `" "` | Define string |
| `=` | Variable assignment |
| `==` | Equality |
| `~=` | Not equal to |
| `>` `>=` | Greater than / greater than or equal to |
| `<` `<=` | Less than / less than or equal to |
| `&` | And |
| `&&` | Short-circuit And |
| `|` | Or |
| `||` | Short-circuit Or |

# MATLAB Cheat Sheet

## 1. Inputs and Outputs

| Command | Meaning |
|---|---|
| `display()` | Output to command line |
| `input()` | Prompt user for input |
| `fprintf()` | Format output |
| `xlsread()` | Read Excel file |
| `xlswrite()` | Write Excel file |
| `readtable()` | Read `.csv` file |
| `table2array()` | Convert table to array |

---

## 2. Variables & Datatypes

| Command | Meaning |
|---|---|
| `double()` | Convert to double |
| `string()` | Convert to string |
| `char()` | Convert to character |
| `logical()` | Convert to logical |
| `true` | Boolean true (1) |
| `false` | Boolean false (0) |

---

## 3. Operators and Special Characters

| Symbol / Command | Meaning |
|---|---|
| `+ - * / ^` | Mathematical operators |
| `.* ./ .^` | Elementwise operators |
| `pi` | 3.14159... |
| `NaN` | Not a Number |
| `Inf` | Infinity |
| `[ ]` | Create a matrix |
| `x = [1, 2; 8, 10]` | Create a 2 × 2 matrix |
| `( )` | Index into matrix |
| `x(1, 2) = 2` | Access or assign a matrix element |
| Order precedence | Determines order of operations |
| `...` | Line continuation |
| `,` | Separate elements of a matrix |
| `;` | Denote a new line and suppress output |
| `%` | Comment |
| `'` | Transpose matrix |
| `' '` | Define character |
| `" "` | Define string |
| `=` | Variable assignment |
| `==` | Equality |
| `~=` | Not equal to |
| `>` `>=` | Greater than / greater than or equal to |
| `<` `<=` | Less than / less than or equal to |
| `&` | And |
| `&&` | Short-circuit And |
| `\|` | Or |
| `\|\|` | Short-circuit Or |

---

## 4. Matrices and Mathematics

| Command | Meaning |
|---|---|
| `a:b:c` | Create sequence from a to c by b |
| `linspace()` | Create evenly-spaced array |
| `sum()` | Sum of array |
| `mean()` | Average of array |
| `range()` | Range of array |
| `size()` | Dimensions of matrix |
| `max()` | Maximum value of array |
| `min()` | Minimum value of array |
| `abs()` | Absolute value |
| `log()` | Natural logarithm |
| `log10()` | Base 10 logarithm |
| `sqrt()` | Square root |
| `e` | Scientific notation (e.g. `7e2`) |
| `cos()` | Cosine function |
| `sin()` | Sine function |
| `tan()` | Tangent function |
| `exp()` | Calculate e to the power of a value |
| `round()` | Round value to nearest integer |
| `ceil()` | Round up |
| `floor()` | Round down |
| `fix()` | Round towards zero |
| `rref()` | Reduced row echelon form |
| `det()` | Calculate determinant |
| `eye()` | Create identity matrix |
| `zeros()` | Create zero matrix |
| `rand()` | Random value between 0 and 1 |
| `randi()` | Random discrete integer value |

---

## 5. Loops and Statements

| Syntax / Command | Meaning |
|---|---|
| `for i = a:b`<br>` actions`<br>`end` | For loop – repeats actions over a specified range |
| `while <condition>`<br>` actions`<br>`end` | While loop – repeats while condition is true |
| `switch <variable>`<br>`case <value>`<br>` actions`<br>`otherwise`<br>` actions`<br>`end` | Switch statement – selects actions based on a variable |
| `if <condition>`<br>` actions`<br>`elseif <condition>`<br>` actions`<br>`else`<br>` actions`<br>`end` | If statement – executes actions depending on conditions |
| `break` | Ends loop immediately |
| `continue` | Skips to the next loop iteration |

---

## 6. Command Line & Setup

| Command | Meaning |
|---|---|
| `clc` | Clear command window |
| `clearvars` | Clear variables |
| `clear all` | Clear everything |
| `close all` | Close all figure windows |
| `format compact` | Display compact output |
| `who` | List workspace variables |
| `whos` | List workspace variables with details |
| `help <function>` | Display help and notes for a function |
| `version` | Display MATLAB version |
| `why` | Display philosophical answers |

---

## 7. Plotting Commands

| Command | Meaning |
|---|---|
| `plot()` | Create 2D plot |
| `plot3()` | Create 3D plot |
| `loglog()` | Create log-log plot |
| `semilogx()` | Log plot (x-axis) |
| `semilogy()` | Log plot (y-axis) |
| `meshgrid()` | Generate meshgrid |
| `surf()` | Create surface plot |
| `scatter()` | Create scatter plot |
| `histogram()` | Create histogram |
| `pie()` | Create pie chart |
| `barplot()` | Create bar plot |
| `colorbar()` | Add colorbar |
| `xlabel()` | Add x-axis label |
| `ylabel()` | Add y-axis label |
| `xlim([ ])` | Set x-axis limits |
| `ylim([ ])` | Set y-axis limits |
| `title()` | Add graph title |
| `legend()` | Add labelled legend |
| `text()` | Add text at coordinates |
| `gtext()` | Add text using mouse click |
| `grid on` | Add grid to plot |
| `hold on` | Plot more data on existing graph |
| `figure()` | Create new figure |
| `subplot()` | Specify subplot within figure |
| `polyfit()` | Obtain fitted coefficients |
| `polyval()` | Calculate fitted y-data |

---

## 8. Plotting Colours

| Code | Colour |
|---|---|
| `r` | Red |
| `b` | Blue |
| `g` | Green |
| `c` | Cyan |
| `m` | Magenta |
| `y` | Yellow |
| `k` | Black |
| `w` | White |

---

## 9. Plotting Line Styles

| Symbol | Line Style |
|---|---|
| `-` | Solid line (default) |
| `--` | Dashed line |
| `:` | Dotted line |
| `-.` | Dash-dot line |

---

## 10. Plotting Shapes / Markers

| Symbol | Shape |
|---|---|
| `.` | Point |
| `o` | Circle |
| `x` | X-mark |
| `+` | Plus |
| `*` | Star |
| `s` | Square |
| `d` | Diamond |
| `v` | Triangle (down) |
| `^` | Triangle (up) |
| `<` | Triangle (left) |
| `>` | Triangle (right) |
| `p` | Pentagram |
| `h` | Hexagram |

---

## 11. Sample Function (.m File)

**File name:** `calcRMSE.m`

```matlab
% Calculate RMSE for Data

function [RMSE] = calcRMSE(y, y_fit)

    % Calculate Root Mean Square Error
    a = y - y_fit;
    a2 = a.^2;
    a3 = mean(a2);
    RMSE = sqrt(a3);

end
```

---

## 12. Sample Anonymous Function

```matlab
calcVolSphere = @(r) 4/3*pi*r^3
```

This creates an anonymous function to calculate the volume of a sphere using radius `r`.

