# Converting Gregorian calendar date to Julian Day Number (JDN)

According to Wikipedia, there are 2 methods to convert the date into Julian Day Number.

-  $Y$: The number of [astronomical year](https://en.wikipedia.org/wiki/Astronomical_year_numbering), i.e., year 1 BC will be `0`, year 2 BC will be `-1`, etc.
-  $M$: The number of calendar month from `1` (January) to `12` (December).
-  $D$: The number of calendar day.
-  $JDN$: Julian Day Number.

### Method 1

$$a=\text{floor}\left(\frac{14-M}{12}\right)$$
$$y=Y+4800-a$$
$$m=M-3+12a$$
$$
JDN=D
+\text{floor}\left(\frac{153m+2}{5}\right)
+365y
+\text{floor}\left(\frac{y}{4}\right)
-\text{floor}\left(\frac{y}{100}\right)
+\text{floor}\left(\frac{y}{400}\right)
-32045
$$

### Method 2

$$a=\text{floor}\left(\frac{M-14}{12}\right)$$
$$y=Y+4800+a$$
$$m=M-2-12a$$
$$
JDN=D
+\text{trunc}\left(\frac{367m}{12}\right)
+365y
+\text{trunc}\left(\frac{y}{4}\right)
-\text{trunc}\left(\frac{3\cdot\text{trunc}\left(\frac{y+100}{100}\right)}{4}\right)
-32075
$$

### Result

We've tested the speed regarding these 2 methods by 20 million random Gregorian dates:

- Method 1: 1000 - 3000 ms
- Method 2: 400 - 700 ms
