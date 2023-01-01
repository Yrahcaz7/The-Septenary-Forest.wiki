# Custom TMT features

**Note: this section is currently being moved/changed/reformatted/updated/etc.**

These are here in case you want to fork this repository to make your own TPT mod.

In that case, these extra features not available in normal TMT will be available for use.

Take note that for challenges will have to add `doReset: true,` unless you don't want a reset of that layer to happen when you enter the challenge.

An additional note: The Primordial Tree includes `rebuyables`, but internally these are really just `buyables`, with the text being displayed to the user saying `rebuyables` instead of `buyables`. Just a clarification.

### `endPoints: Decimal`

**This is a constant variable (located in mod.js).** It overrides the `isEndgame()` function by defining an amount of base points you need to win the game. Also displays this amount along with your point name in the info tab if you choose to use it. Very handy if you don't need a complicated endgame trigger condition.

### `color: string`

**This is a property you can put on an achievement or a milestone.** It overrides the default color of that achievement or milestone.

### `buttonText: [string, string, string, string]`

**This is a property you can put on a challenge.** It overrides the default button text on the challenge. The array's syntax is [`replace "Finish"`, `replace "Exit Early"`, `replace "Completed"`, `replace "Start"`]. [Falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) values will be taken as you  want the default for that value.

### `doReset: boolean`

**This is a property you can put on a challenge.** If true, it makes the challenge do a reset of its layer on enter and exit.

### `noAutoExit: boolean`

**This is a property you can put on a challenge.** If true, it makes you not exit the challenge on any prestiges (normally, when you do a prestige at or above the row the active challenge is in, it automatically exits it.)

### `onPrestigeIsAfterGain: boolean`

**This is a property you can put on a layer.** If true, it makes the `onPrestige()` function of that layer trigger after prestige resource gain but before resetting anything. A very technical property, only to be used in specific cases.

### `hasBuyable(layer, id)`

**This is a function that can be used anywhere.** This should be used like the other `hasFeature()` functions. Returns true if you have more than 0 of the specified buyable, else returns false. Also always returns false when its layer is deactivated.

### `overrideTooltip(layer)`

**This is a global function.** What this function returns overrides all tree node tooltips. You can use the layer parameter to make it only apply to certain layers. If it returns a [falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) value, however, it will use the default.

### `overridePointDisplay()`

**This is a global function.** What this function returns overrides the point display at the top of the page. Any extra display things will still be displayed; this just replaces the point and point per second display. If it returns a [falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) value, however, it will use the default.

### `overrideTreeNodeClick(layer)`

**This is a global function.** This function should return another function, which overrides what happens when you click on a tree node. If it does not return a function, it will use the default (which, if it is a layer, is going to that layer's tab).

# Break Eternity Functions

> Note: the syntax of all the functions is `Decimal.function(...parameters)`.
>
> Decimals can be created with `new Decimal(value)`. Above the normal number limit (`1.79e308`), `value` has to be a string, not a number, or else it will be interpreted as `Infinity`.

## Format Conversions

`fromComponents(sign, layer, mag)`, `fromMantissaExponent(mantissa, exponent)`
> Converts various components to decimals.

`fromComponents_noNormalize(sign, layer, mag)`, `fromMantissaExponent_noNormalize(mantissa, exponent)`
> Same as above, but does not normalize the output.

`fromDecimal(value)`, `fromNumber(value)`, `fromString(value)`
> Returns the value after converting it to a Decimal.

`fromValue(value)`
> Same as above, but accepts any input type.

`toNumber()`, `mantissaWithDecimalPlaces()`, `magnitudeWithDecimalPlaces()`, `toString()`, `toExponential()`, `toFixed()`, `toPrecision()`, `valueOf()`, `toJSON()`, `toStringWithDecimalPlaces()`
> Returns the converted decimal for the type/format above.

## Basic Math

`abs()`
> Absolute value for decimals.

`neg()`, `negate()`, `negated()`
> Reverses the decimals' sign (positive to negative and vise versa).

`sign()`, `sgn()`
> For positive input, returns 1. For negative, returns -1. For positive and negative zeros, returns itself.

`round()`, `floor()`, `ceil()`, `trunc()`
> Normal rounding, rounding down, rounding up, and truncation, respectively.

`add(value)`, `plus(value)`
> Addition for decimals.

`sub(value)`, `subtract(value)`, `minus(value)`
> Subtraction for decimals.

`mul(value)`, `multiply(value)`, `times(value)`
> Multiplication for decimals.

`div(value)`, `divide(value)`, `divideBy(value)`, `dividedBy(value)`
> Division for decimals.

`recip()`, `reciprocal()`, `reciprocate()`
> Find the reciprocal of the decimal.

## Comparators

`cmp(value)`, `compare(value)`
> Compares two values, and returns -1 for less than, 0 for equals, and 1 for greater than.

`cmpabs(value)`
> The same as **cmp()** and **compare()** but absolute values the numbers before calculating

`eq(value)`, `equals(value)`
> Returns true if the values are equal.

`neq(value)`, `notEquals(value)`
> Returns true if the values are not equal.

`lt(value)`, `gt(value)`
> Returns true if the value is less than or greater than, respectively.

`lte(value)`, `gte(value)`
> Returns true if the value is less than or equal to, or greater than or equal to, respectively.

`max(value)`, `min(value)`
> Returns the value that is bigger or smaller, respectively.

`maxabs(value)`, `minabs(value)`
> Returns the absolute value that is bigger or smaller, respectively.

`clamp(min, max)`
> Returns the value if it is between the minimum and maximum.

`clampMin(min)`, `clampMax(max)`
> The same as **clamp()** but only applies min or max, respectively.

`cmp_tolerance(value, tolerance)`, `compare_tolerance(value, tolerance)`, `eq_tolerance(value, tolerance)`, `equals_tolerance(value, tolerance)`
> Returns true if the values are equal, with a relative tolerance.

`neq_tolerance(value, tolerance)`, `notEquals_tolerance(value, tolerance)`
> Returns true if the values are not equal, with a relative tolerance.

`lt_tolerance(value, tolerance)`, `gt_tolerance(value, tolerance)`
> Returns true if the value is less than or greater than, respectively (with a relative tolerance).

`lte_tolerance(value, tolerance)`, `gte_tolerance(value, tolerance)`
> Returns true if the value is less than or equal to, or greater than or equal to, respectively (with a relative tolerance).

## Advanced Math

`log(value)`, `logarithm(value)`
> Takes the logarithm (with a base of your choosing) of the decimal.

`ln()`, `log2()`, `log10()`
> Takes the natural logarithm, base 2 logarithm, or base 10 logarithm of the decimal, respectively.

`absLog10()`
> The same as **log10()** but takes the absolute value of your input before calculating.

`pLog10()`
> The same as **log10()** but if you input a negative number, it returns 0.

`pow(value)`
> Raises the decimal to the power of a value of your choosing.

`exp()`, `sqr()`, `cube()`, `pow10()`
> Raises the decimal to the power of e (the natural logarithm base), 2, 3, or 10, respectively.

`pow_base(value)`
> Raises a value of your choosing to the power of the decimal.

`root(value)`
> Takes the root (with a base of your choosing) of the decimal.

`sqrt()`, `cbrt()`
> Takes the square (base 2) root, or the cube (base 3) root of the decimal, respectively.

`factorial()`
> Takes the factorial of the decimal.

`gamma()`
> Takes the gamma function of the decimal.

`lngamma()`
> Is literally just **gamma()** taken to the natural logarithm.

`tetrate(height = 2, payload = 1)`, `iteratedexp(height = 2, payload = 1)`
> Raises the decimal to the power of itself (height) times in a row.
>
> If the payload is not 1, then it is 'iterated exponentiation', the result of exping (payload) to base (decimal) (height) times.

`iteratedlog(base = 10, times = 1)`
> The result of applying log (base) 'times' times in a row.
>
> Equivalent to tetrating to a negative height.

`slog(base = 10)`
> Returns what height you'd have to get the decimal from tetrate (base).
>
> Note: base cannot be higher than 1.79e308.

`ssqrt()`
> The same as **slog()** but always has a base of 2.

`layeradd(diff, base)`
> Adds layers to the Decimal, even fractional layers (can also subtract if you enter a negative number),
>
> like adding 'diff' to the number's slog (base) representation.
>
> Similar to tetrate base (base) and iterated log base (base).

`layeradd10(diff)`
> The same as **Layeradd()** but always has a base of 10.

`lambertw(value)`
> The Lambert W function, also called the omega function or product logarithm, is the solution W(x) === x*e^x.

`pentate(value, height = 2, payload = 1)`
> The result of tetrating 'height' times in a row.

## Trig Functions

`sin()`, `asin()`
> Sine and inverse sine function for decimals.

`cos()`, `acos()`
> Cosine and inverse cosine function for decimals.

`tan()`, `atan()`
> Tangent and inverse tangent function for decimals.

`sinh()`, `asinh()`
> Hyperbolic sine and inverse hyperbolic sine function for decimals.

`cosh()`, `acosh()`
> Hyperbolic cosine and inverse hyperbolic cosine function for decimals.

`tanh()`, `atanh()`
> Hyperbolic tangent and inverse hyperbolic tangent function for decimals.

## Special Formulas

`affordGeometricSeries(resourcesAvailable, priceStart, priceRatio, currentOwned)`
> If you're willing to spend (resourcesAvailable), and you want to buy something with multiplicatively increasing cost each purchase, how much of it can you buy?
>
> Other parameters: priceStart = starting price, priceRatio = multiplying cost, currentOwned = amount already owned.

`sumGeometricSeries(numItems, priceStart, priceRatio, currentOwned)`
> How much resource would it cost to buy (numItems) items if you already have (currentOwned),
>
> the initial price is (priceStart), and it multiplies the cost by (priceRatio) each purchase?

`affordArithmeticSeries(resourcesAvailable, priceStart, priceAdd, currentOwned)`
> If you're willing to spend (resourcesAvailable), and you want to buy something with additively increasing cost each purchase, how much of it can you buy?
>
> Other parameters: priceStart = starting price, priceRatio = multiplying cost, currentOwned = amount already owned.

`sumArithmeticSeries(numItems, priceStart, priceAdd, currentOwned)`
> How much resource would it cost to buy (numItems) items if you already have (currentOwned),
>
> the initial price is (priceStart) and it adds (priceAdd) each to the cost purchase?

`efficiencyOfPurchase(cost, currentRpS, deltaRpS)`
> When comparing two purchases that cost (resource) and increase your resource/sec by (deltaRpS),
>
> the lowest efficiency score is the better one to purchase.

If anything on this page is inaccurate, please report an [Issue](https://github.com/Yrahcaz7/The-Primordial-Tree/issues/new/choose).
