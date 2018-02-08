# Rail Fence Cipher
## Positive testing
### Name
Rail_fence_cipher_positive_test
### Input
A string of "Test input" with 3 rails.
### Expected output
Here is the working out of what the rail fence cipher should go through for a string of “Test input” with 3 rails.
```
T . . .  . . . u .
. e . t . i . p . t
. . s . . . n . . .
```

This process should then produce a final encrypted string of…

`T uetiptsn`
### Result
(Pass / Fail)

## Negative testing
### Name
Rail_fence_cipher_negative_test
### Input
A valid string of “Test”, but 0 rails. An error should be displayed to the user because you can not have 0 rails to encrypt. 
### Expected output
Since the input does not satisfy the conditions required for an encrypted message, an error message is displayed saying that the user entered invalid data.
### Result
(Pass / Fail)

# Caesar Cipher
## Positive testing
### Name
Caesar_cipher_positive_test
### Input
A string of "Test" with a letter shift of 3.
### Expected output
Here is the working out of a Caesar cipher with a string input of “Test” and a letter shift of 3.
The predefined alphabet in the code is:

`abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ`

When letters are shifted by 3 it produces the alphabet:

`defghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZabc`

The four letters we want to substitute are T, e, s and t. Therefore we substitute these letters with those three letters later than them. This means…

```
T goes to W
e goes to h
s goes to v
t goes to w
```

Therefore the output is Whiw.
### Result
(Pass / Fail)

## Negative testing
### Name
Caesar_cipher_negative_test
### Input
A blank string, ""
### Expected output
Since the input does not satisfy the conditions required for an encrypted message, an error message is displayed instructing the user not to input a blank string.
### Result
(Pass / Fail)

# Mixed Cipher
## Positive testing
### Name
Mixed_cipher_positive_test
### Input
A string of "Test" with 3 rails.
### Expected output
A string of `Whwv` should be displayed to the user.
### Result
(Pass / Fail)

## Negative testing
### Name
Mixed_cipher_positive_test
### Input
A string of "Test" and 5 rails
### Expected output
You cannot have more rails than there are characters in the inputted string, therefore an error should be displayed. 
### Result
(Pass / Fail)