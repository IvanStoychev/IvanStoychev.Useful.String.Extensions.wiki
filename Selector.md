This is a list of all methods in the "Selector" class.
The class isn't actually accessible from the NuGet package but it is used to logically separate methods for better organization.

* [Substring (**string** _startString_, **string** _endString_, **StringInclusionOptions** _stringInclusionOptions_)](#substring-string-startstring-string-endstring-stringinclusionoptions-stringinclusionoptions)
* [Substring (**string** _startString_, **bool** _inclusive_)](#substring-string-startstring-bool-inclusive)
* [Substring (**string** _startString_, **int** _length_, **bool** _inclusive_)](#substring-string-startstring-int-length-bool-inclusive)

***

### Substring (**string** _startString_, **string** _endString_, **StringInclusionOptions** _stringInclusionOptions_) <a name="substring-string-startstring-string-endstring-stringinclusionoptions-stringinclusionoptions"/>
_Introduced in version 1.0.0_

<br/>Retrieves a substring located between the first instance of the given _startString_ and the first instance of the given _endString_.
<br/>The _stringInclusionOptions_ parameter dictates which of the _startString_ and _endString_ are included in the returned substring.

<br/>

### Substring (**string** _startString_, **bool** _inclusive_) <a name="substring-string-startstring-bool-inclusive"/>
_Introduced in version 1.0.0_

<br/>Retrieves the substring starting from the first instance of the given _startString_ to the end of this instance.
<br/>The _inclusive_ dictates whether the _startString_ is included in the returned substring.

<br/>

### Substring (**string** _startString_, **int** _length_, **bool** _inclusive_) <a name="substring-string-startstring-int-length-bool-inclusive"/>
_Introduced in version 1.0.0_

<br/>Retrieves a substring starting at the first occurrence of the given _startString_ with the specified _length_.
