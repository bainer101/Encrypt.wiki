# Transposition Cipher
## Name
Rail fence cipher
## Input
A string of the text that the user wants to encrypt and the number of rails to be used in the encryption
## Pre-conditions
The text box isn’t empty, and the number of rails does not exceed the number of characters in the string but more than 0
## Source
A text box in the main user interface to get the text to encrypt and another text box in a separate user interface to input the number of rails.
## Function description
Rail fence ciphers write the given text downwards and diagonally over a number of rows called “rails”. Once all the text has been arranged in this zigzag pattern, then the text is read from left to right, top row to bottom. Here is an example of using the words “I AM A RAIL FENCE CIPHER”.
I . . . R . . . F . . . E . . . H . .
. A . A . A . L . E . C . C . P . E .
. . M . . . I . . . N . . . I . . . R

The encrypted text would be IRFEHAAALECCPEMINIR, this text is read from left to right on the top row, and then it does the same for each row downwards.
 
## Outputs
Outputs the encrypted text to a read only text box. I am using a read only text box instead of a label because you can highlight the text and copy and paste it.
## Post conditions
The system has correctly encrypted the text that was supplied to it.

# Substitution Cipher
## Name
Caesar cipher.
## Input
A string of the text that the user wants to encrypt.
## Pre-conditions
The text box isn’t empty
## Source
A text box in the main user interface to get the text to encrypt.
## Function description
The Caesar Cipher substitutes every letter in the given string with the letter that comes 3 places after it in the alphabet. My code will have the alphabet defined as the letters a-z followed by A-Z, therefore three letters after z is C and three letters after C is F.
For example, if I entered the string “Encrypt” and I wanted to shift 3 letters to the right, the encrypted text would be:
E -> F, G, H -> H
n -> o, p, q -> q
c -> d, e, f -> f
r -> s, t, u -> u
y -> z, A, B -> B
p -> q, r, s -> s
t -> u, v, w -> w

HqfuBsw
## Outputs
Outputs the encrypted text to a read only text box. I am using a read only text box instead of a label because you can highlight the text and copy and paste it.
## Post conditions
The system has correctly encrypted the text that was supplied to it.
# Mixed Cipher
## Name
Mixed Cipher
## Input
A string of the text that the user wants to encrypt and the number of rails to be used in the encryption
## Pre-conditions
The text box isn’t empty and the number of rails does not exceed the number of characters in the string but more than 0
## Source
A text box in the main user interface to get the text to encrypt and a text box in a separate user interface to input the number of rails
## Function description
This method of encryption runs the transposition cipher and then, by using the encrypted result as the input, runs the substitution cipher.
## Outputs
Outputs the encrypted text to a read only text box. I am using a read only text box instead of a label because you can highlight the text and copy and paste it.
## Post conditions
The system has correctly encrypted the text that was supplied to it.
