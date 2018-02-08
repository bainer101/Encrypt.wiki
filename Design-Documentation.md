# Flowcharts
## Overview
![](https://image.ibb.co/k7eXix/overview.png)

This flowchart is a general flowchart that applies to all encryption/decryption method.

If the user clicks one of the encryption/decryption buttons then the program retrieves the data the user had entered in the textbox, this is the data that will be encrypted/decrypted.

Once the program retrieves the data it will then go through the process of encrypting/decrypting the data, this turns the user’s inputted data into information that can be displayed back to the user. 

Each button has an encryption or decryption method associated with it, with the label on the button being the name of the cipher.

Finally, the final message is displayed to the user in a read only text box so that the user can copy/paste the message to do whatever they want with it.
## Rail Fence Cipher
### Encrypt
![](https://preview.ibb.co/m3bTOx/rfef.png)

When the user clicks the rail fence cipher encryption button, the program will take the text the user entered then check if it is blank, if it is then an error is displayed, otherwise, the process continues.

Next the program will take the number of rails that will be used from the user’s input in a textbox. 

Now a loop will be used for the encryption method. For each character in the string of the text to be encrypted, that character will be added to each rail. If there are no more rails, the program puts the characters in rails backwards.
 An example is the text ‘ABDEF’ in 3 rails. First A goes in the first rail, then B in the second, then C in the third, since this is the last rail then it works backwards. Therefore, D goes in the second rail and E goes in the first. Since there are no more rails before that, then it goes forwards again, and F goes in the second rail.

The program will each of the strings for the rails and then combine them. In the example above, the first rail has the string ‘AE’, ‘BDF’ is added to this and then ‘C’ is added to these. These combined makes the string ‘AEBDFC’ and this is then displayed to the user.

### Decrypt
![](https://preview.ibb.co/hGSUVc/rfdf.png)

When the user clicks the rail fence cipher encryption button, the program will take the text the user entered then check if it is blank, if it is then an error is displayed, otherwise, the process continues.

Next the program will take the number of rails that will be used from the user’s input in a textbox. 
Using the rails from the user’s input, the program will calculate the cycle. This cycle is used to discover the distance between each letter in the rails. This is calculated using the formula (number of rails * 2) – 2.

The program will now take the first few characters in the string and will put them in the first rail. These characters will be spaced out with a cycle number of units between each character. When there is no more room for additional characters in the top rail, the program moves onto the next rail.

For each rail that is before the last rail and after the first rail, the characters will be placed to the left/right of the character in the rail above/below it, depending on the direction of the diagonal line.
The last rail uses the same method as the first.

Finally, the decrypted text is read in a diagonal pattern, like VVV. This is read from the top left, to the bottom middle, and then to the top right. These characters are appended to each other and are displayed to the user as the final decrypted text.

## Caesar Cipher
### Encrypt and Decrypt
![](https://preview.ibb.co/jJ9wbH/ccbf.png)

When the user clicks the Caesar cipher button the program will take the text the user entered then check if it is blank, if it is then an error is displayed, otherwise, the process continues. 

A predefined list of the alphabet is created, this will be used to map out what characters will be replaced with what.
Each letter in the predefined alphabet list is mapped with the letter that comes three places after it in the predefined alphabet.

For each letter in the inputted text, replace it with the letter that is mapped to it.
Display the final replaced characters.

## Mixed Cipher
### Encrypt
![](https://preview.ibb.co/jGDBAc/mcef.png)

This program runs the encryption methods from the other two ciphers and combines their outputs.

### Decrypt
![](https://preview.ibb.co/dFjq3x/mcdf.png)

This program runs the decryption methods from the other two ciphers and combines their outputs.


# Pseudocode
## Rail Fence Cipher
### Encrypt
```
Get input text from user
Get number of rails from user
While there are characters left in the string:
	If there are spaces in the current rail:
		Add the current character
	Else:
		If there’s another rail:
			Go to next rail
		Else:
			Go back to the rail before
Add all rails together
Display to the user
```
### Decrypt
```
Get input text from user
Get number of rails from user
Cycle = (number of rails * 2) – 2
While there are characters left:
	If it’s the first or last rail:
		Add character with cycle unit distance between them
		If there isn’t room for more characters:
			If it’s the first rail:
				Go to the next rail
	Else:
		If the direction is downwards:
			Set character to the right of the character in the rail above
		Else:
			Set character to the right of the character in the rail below
```

## Caesar cipher
### Encrypt and Decrypt
```
Get input text from user
Alphabet = “abcdefghijklmnopqrstuvwyzABCDEFGHIJKLMNOPQRSTUVWXYZ”
Use dictionary to map alphabet to letters three after
For each letter in the user’s input:
	Replace letter with the letter three after
Display to the user
```

## Mixed Cipher
### Encrypt
```
Run the rail fence cipher encryption function
Run the Caesar cipher encryption function
```
### Decrypt
```
Run the Caesar cipher decryption function
Run the rail fence cipher encryption function
```

# Storyboard
![](https://preview.ibb.co/i619wH/storyboard.png)

As you can see from my storyboard, I am going to give my program a computer console theme. 

There is only one input box for the user to enter their data into, this will be the data that the user wants to encrypt/decrypt.

There are six buttons, three for the encryption methods and three for the decryption methods. Each of these buttons are labelled appropriately with the method that they will be using.

