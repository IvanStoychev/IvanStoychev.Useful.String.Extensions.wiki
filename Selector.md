This is a list of all methods in the "Selector" class.
The class isn't actually accessible from the NuGet package but it is used to logically separate methods for better organization.

* [SubstringStart (**string** _endString_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_)](#substringstart-string-endstring-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture)
* [SubstringStartLast (**string** _endString_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_)](#substringstartlast-string-endstring-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture)
* [Substring (**string** _startString_, **int** _length_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_)](#substring-string-startstring-int-length-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture)
* [Substring (**string** _startString_, **string** _endString_, **StringInclusionOptions** stringInclusionOptions = StringInclusionOptions._IncludeNone_, **StringComparison** stringComparison = StringComparison._CurrentCulture_)](#substring-string-startstring-string-endstring-stringinclusionoptions-stringinclusionoptions-=-stringinclusionoptions.includenone-stringcomparison-stringcomparison-=-stringcomparison.currentculture)
* [SubstringLast (**string** _startString_, **string** _endString_, **StringInclusionOptions** stringInclusionOptions = StringInclusionOptions._IncludeNone_, **StringComparison** stringComparison = StringComparison._CurrentCulture_)](#substringlast-string-startstring-string-endstring-stringinclusionoptions-stringinclusionoptions-=-stringinclusionoptions.includenone-stringcomparison-stringcomparison-=-stringcomparison.currentculture)
* [SubstringEnd (**string** _startString_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_)](#substringend-string-startstring-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture)
* [SubstringEndLast (**string** _startString_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_)](#substringendlast-string-startstring-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture)
* [SubstringEndLast (**string** _startString_, **int** _length_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_)](#substringendlast-string-startstring-int-length-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture)

***

### SubstringStart (**string** _endString_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_) <a name="substringstart-string-endstring-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture"/>
_Introduced in version 1.0.0_

<br/>Returns everything from the start of the original string to the first occurrence of the given *endString*.

Example:

    string exampleString = "From start to the finish of the finish line."
    string endString = "finish";
    string substring = exampleString.SubstringStart(endString);
    
    // The variable "substring" will have the value "From start to the ".

<br/>

### SubstringStartLast (**string** _endString_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_) <a name="substringstartlast-string-endstring-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture"/>
_Introduced in version 1.0.0_

<br/>Returns everything from the start of the original string to the last occurrence of the given *endString*.

Example:

    string exampleString = "From start to the finish of the finish line."
    string endString = "finish";
    string substring = exampleString.SubstringStart(endString);
    
    // The variable "substring" will have the value "From start to the finish of the ".

<br/>

### Substring (**string** _startString_, **int** _length_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_) <a name="substring-string-startstring-int-length-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture"/>
_Introduced in version 1.0.0_

<br/>Returns a *length* of characters from the end of the first occurrence of the given *startString*. The returned value can contain *startString* if *inclusive* is "true".

An **ArgumentOutOfRangeException** exception will be thrown if the given *length* is bigger than the amount of remaining characters from the end of the first occurrence of the given *startString* to the end of the original string.
<br/>I.e. `"asd123asd456".Substring("asd, 23")` will throw an exception because there are only 9 characters ("123asd456") left after the first "asd" but the method requested 23.
<br/>If you want to select everything from a given substring to the end of the original instance use the [SubstringEnd (**string** _startString_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_)](#substringend-string-startstring-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture) method.

<br/>

### Substring (**string** _startString_, **string** _endString_, **StringInclusionOptions** stringInclusionOptions = StringInclusionOptions._IncludeNone_, **StringComparison** stringComparison = StringComparison._CurrentCulture_) <a name="substring-string-startstring-string-endstring-stringinclusionoptions-stringinclusionoptions-=-stringinclusionoptions.includenone-stringcomparison-stringcomparison-=-stringcomparison.currentculture"/>
_Introduced in version 1.0.0_

<br/>Returns everything between the first occurrences of *startString* and *endString*. Whether *startString* and/or *endString*, themselves, are returned is controlled by the *stringInclusionOptions* argument.

<br/>

### SubstringLast (**string** _startString_, **string** _endString_, **StringInclusionOptions** stringInclusionOptions = StringInclusionOptions._IncludeNone_, **StringComparison** stringComparison = StringComparison._CurrentCulture_) <a name="substringlast-string-startstring-string-endstring-stringinclusionoptions-stringinclusionoptions-=-stringinclusionoptions.includenone-stringcomparison-stringcomparison-=-stringcomparison.currentculture"/>
_Introduced in version 1.0.0_

<br/>Returns everything between the first occurrence of *startString* and the last occurrence of *endString*. Whether *startString* and/or *endString*, themselves, are returned is controlled by the *stringInclusionOptions* argument.

<br/>

### SubstringEnd (**string** _startString_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_) <a name="substringend-string-startstring-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture"/>
_Introduced in version 1.0.0_

<br/>Returns everything from the first occurrence of the given *endString* to the end of the original string.

<br/>

### SubstringEndLast (**string** _startString_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_) <a name="substringendlast-string-startstring-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture"/>
_Introduced in version 1.0.0_

<br/>Returns everything from the last occurrence of the given *endString* to the end of the original string.

<br/>

### SubstringEndLast (**string** _startString_, **int** _length_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_) <a name="substringendlast-string-startstring-int-length-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture"/>
_Introduced in version 1.0.0_

<br/>Returns a *length* of characters from the end of the last occurrence of the given *startString*. The returned value can contain *startString* if *inclusive* is "true".

An **ArgumentOutOfRangeException** exception will be thrown if the given *length* is bigger than the amount of remaining characters from the end of the last occurrence of the given *startString* to the end of the original string.
<br/>I.e. `"asd123asd456".SubstringEndLast("asd, 23")` will throw an exception because there are only 3 characters ("456") left after the last "asd" but the method requested 23.
<br/>If you want to select everything from the last occurrence of a given substring to the end of the original instance use the [SubstringEndLast (**string** _startString_, **bool** inclusive = _false_, **StringComparison** stringComparison = StringComparison._CurrentCulture_)](#substringendlast-string-startstring-bool-inclusive-=-false-stringcomparison-stringcomparison-=-stringcomparison.currentculture)