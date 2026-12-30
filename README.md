# AES-Encryption-Decryption-app-by-py
AES ENCRYPTION AND DECRYPTION
Python Tkinter GUI — Complete Code Walkthrough

Beginner-friendly explanations • Encryption and decryption workflow • Presentation script • Lecturer questions
 
1. Overview of the application
This application uses the Advanced Encryption Standard (AES) to protect a text message. It provides a graphical user interface (GUI) built with Tkinter. The user enters a plaintext message and a secret key, clicks Encrypt, and receives ciphertext. The user can paste that ciphertext back into the application and click Decrypt to recover the original message.
The program uses AES in EAX mode. EAX provides confidentiality and authenticated verification: the program can detect if the encrypted data has been changed or if the supplied key is incorrect.
2. Importing the libraries
from tkinter import *
from tkinter import messagebox
import base64
import binascii
 
# pycryptodome
from Crypto.Cipher import AES
Explanation:
•	from tkinter import * imports Tkinter names used to build the window, labels, text boxes, input fields and buttons.
•	from tkinter import messagebox imports popup-message functions, including showerror().
•	import base64 imports tools for converting binary data into Base64 text and back. Base64 is encoding, not encryption.
•	import binascii imports binary/ASCII conversion utilities. The program catches binascii.Error when invalid Base64 data is supplied.
•	from Crypto.Cipher import AES imports the AES cipher implementation from the PyCryptodome package.
3. Creating the main window
window = Tk()
window.title("AES Encryption and Decryption")
window.geometry("500x400")
window.configure(bg="#f0f0f0")
•	Tk() creates the main application window.
•	title() sets the text shown in the window title bar.
•	geometry("500x400") sets the window width to 500 pixels and height to 400 pixels.
•	configure(bg="#f0f0f0") sets a light-grey background colour.
4. Building the user interface
4.1 Plaintext / decrypted-text area
plaintext_label = Label(window, text="Plaintext / Decrypted text:", bg="#f0f0f0")
plaintext_label.pack(pady=10)
plaintext_text = Text(window, height=5, width=50)
plaintext_text.pack(pady=10)
•	Label() creates a text label. The label tells the user what the following text area is for.
•	Text() creates a multi-line text box. height=5 gives it five lines of height; width=50 sets its approximate character width.
•	pack() places each widget in the window. pady=10 adds vertical spacing.
4.2 Secret-key area
key_label = Label(window, text="Key:", bg="#f0f0f0")
key_label.pack(pady=10)
key_entry = Entry(window, width=50, show="*")
key_entry.pack(pady=10)
•	Entry() creates a single-line input field for the secret key.
•	show="*" displays asterisks instead of the characters typed. This only hides the key visually; it does not encrypt or securely store it.
4.3 Ciphertext area
ciphertext_label = Label(
    window,
    text="Ciphertext (paste encrypted text here):",
    bg="#f0f0f0"
)
ciphertext_label.pack(pady=10)
ciphertext_text = Text(window, height=5, width=50)
ciphertext_text.pack(pady=10)
•	This label tells the user where encrypted text should appear or be pasted.
•	The Text widget is multi-line, allowing longer ciphertext to be displayed or pasted.
•	The same box is used as the output after encryption and as the input before decryption.
5. Encryption function
The encryption function validates the key, reads the plaintext, encrypts it with AES-EAX, packages the nonce and authentication tag with the ciphertext, then displays the result as Base64 text.
5.1 Define the function and validate the key
def encryption_btn():
    key = read_key()
    if key is None:
        return
•	def defines a function named encryption_btn().
•	read_key() retrieves the key and checks its length.
•	If read_key() returns None, the key is invalid. return stops the encryption function.
5.2 Read the plaintext
    plaintext = plaintext_text.get("1.0", "end-1c").encode("utf-8")
•	get() retrieves the contents of the Tkinter Text widget.
•	"1.0" means line 1, character 0 — the start of the text box.
•	"end-1c" means stop one character before Tkinter’s end position, excluding the extra newline that a Text widget keeps at the end.
•	encode("utf-8") converts the Python string into bytes. AES operates on bytes, not directly on ordinary Python strings.
5.3 Reject an empty message
    if not plaintext:
        messagebox.showerror("Empty Plaintext", "Enter text to encrypt.")
        return
•	if not plaintext checks whether the byte string is empty.
•	showerror() displays an error popup.
•	return stops the function so an empty message is not encrypted.
5.4 Create AES-EAX and encrypt
    cipher = AES.new(key, AES.MODE_EAX)
    ciphertext, tag = cipher.encrypt_and_digest(plaintext)
•	AES.new() creates an AES cipher object using the supplied key.
•	AES.MODE_EAX selects EAX mode, an authenticated-encryption mode.
•	EAX generates a nonce. A nonce is a value used once with a particular key; it helps ensure that encrypting the same message again produces a different result.
•	encrypt_and_digest() encrypts the plaintext and produces an authentication tag.
•	ciphertext is the encrypted message. tag is used later to verify the data during decryption.
5.5 Package and encode the encrypted data
    encrypted_data = base64.b64encode(
        cipher.nonce + tag + ciphertext
    ).decode("ascii")
•	cipher.nonce gets the nonce generated by the AES cipher.
•	The + operator joins the nonce, authentication tag and ciphertext in that order.
•	base64.b64encode() converts the combined bytes into Base64 bytes so the result can be represented as text.
•	decode("ascii") converts those Base64 bytes into a normal Python string for display and copying.
The program’s data layout is:
[ 16-byte nonce ][ 16-byte authentication tag ][ ciphertext bytes ]
In this program, AES-EAX uses a 16-byte nonce by default. The tag produced by this implementation is also 16 bytes.
5.6 Display the ciphertext
    ciphertext_text.delete("1.0", "end")
    ciphertext_text.insert("1.0", encrypted_data)
•	delete() clears any old ciphertext from the text box.
•	insert() places the new Base64 ciphertext at the beginning of the box.
5.7 Create the Encrypt button
encryption_btn_widget = Button(
    window,
    text="Encrypt",
    command=encryption_btn
)
encryption_btn_widget.pack()
•	Button() creates a clickable button in the main window.
•	text="Encrypt" sets the text displayed on the button.
•	command=encryption_btn connects the button to the function. The parentheses are omitted so Tkinter calls the function when the button is clicked, rather than immediately.
•	pack() displays the button.
6. Decryption function
The decryption function takes Base64 ciphertext, converts it back to bytes, separates the nonce, tag and ciphertext, then uses AES-EAX to decrypt and authenticate the data.
6.1 Define the function and validate the key
def decryption_btn():
    key = read_key()
    if key is None:
        return
•	Defines the function called when the user clicks Decrypt.
•	read_key() checks the key. If it is invalid, the function stops.
6.2 Read the ciphertext
    encrypted_text = ciphertext_text.get("1.0", "end-1c").strip()
    if not encrypted_text:
        messagebox.showerror("Empty Ciphertext", "Enter text to decrypt.")
        return
•	get() retrieves the ciphertext from the text box.
•	"1.0" starts at the beginning; "end-1c" excludes the Text widget’s final newline.
•	strip() removes whitespace from the beginning and end of the pasted text.
•	If no ciphertext was entered, showerror() displays a message and return stops decryption.
6.3 Decode Base64 and split the data
    try:
        encrypted_data = base64.b64decode(encrypted_text)
        nonce = encrypted_data[:16]
        tag = encrypted_data[16:32]
        ciphertext = encrypted_data[32:]
•	try begins a block of code where expected errors will be caught.
•	b64decode() converts the Base64 string back into bytes.
•	encrypted_data[:16] extracts bytes 0–15, the 16-byte nonce.
•	encrypted_data[16:32] extracts bytes 16–31, the 16-byte authentication tag.
•	encrypted_data[32:] extracts everything from byte 32 onward, which is the ciphertext.
Python slicing uses a start position inclusive and an end position exclusive. Therefore, [16:32] contains 16 bytes.
6.4 Recreate the cipher and decrypt
        cipher = AES.new(key, AES.MODE_EAX, nonce=nonce)
        plaintext = cipher.decrypt_and_verify(ciphertext, tag)
•	AES.new() creates a new AES-EAX cipher object for decryption.
•	It uses the same secret key and the nonce that were stored with the encrypted data.
•	decrypt_and_verify() decrypts the ciphertext and checks the authentication tag.
•	If the tag is not valid, verification fails and an exception is raised. This can happen if the key is wrong or the encrypted data was altered.
6.5 Handle decryption errors
    except (binascii.Error, ValueError, UnicodeDecodeError):
        messagebox.showerror(
            "Decryption Failed",
            "The ciphertext is invalid or the key is incorrect."
        )
        return
•	except catches the listed errors so the application can show a helpful message instead of terminating.
•	binascii.Error can occur when Base64 input is malformed.
•	ValueError can occur when the data is unsuitable for the cipher or authentication verification fails.
•	UnicodeDecodeError can occur when decrypted bytes cannot be decoded as UTF-8. In this exact program, the UTF-8 decode is performed after the try/except block, so this exception is not actually caught by the shown except clause. See the improvement note below.
•	The error popup tells the user that the ciphertext may be invalid or the key may be incorrect.
6.6 Display the recovered plaintext
    plaintext_text.delete("1.0", "end")
    plaintext_text.insert("1.0", plaintext.decode("utf-8"))
•	delete() clears the old plaintext or decrypted text.
•	decode("utf-8") converts the decrypted bytes back into a readable Python string.
•	insert() displays the recovered message in the plaintext text box.
6.7 Create the Decrypt button
decryption_btn_widget = Button(
    window,
    text="Decrypt",
    command=decryption_btn
)
decryption_btn_widget.pack()
•	Creates the Decrypt button, connects it to decryption_btn(), and displays it in the window.
7. Key-reading and validation function
def read_key():
    key_text = key_entry.get()
    key_bytes = key_text.encode("utf-8")
 
    if len(key_bytes) != 16:
        messagebox.showerror(
            "Invalid Key",
            "The key must be 16 bytes long."
        )
        return None
 
    return key_bytes
•	key_entry.get() retrieves the key typed into the Entry widget.
•	encode("utf-8") converts the key from text into bytes.
•	len(key_bytes) counts the number of bytes. != means “not equal to”.
•	AES-128 requires a key of 128 bits, which is 16 bytes because each byte contains 8 bits.
•	If the key is not exactly 16 bytes, showerror() displays an error and return None indicates that no valid key is available.
•	If the key is valid, return key_bytes sends the byte-form key back to the calling function.
AES supports 16-byte (128-bit), 24-byte (192-bit), and 32-byte (256-bit) keys. This application intentionally accepts only the 16-byte AES-128 option.
Important: 16 characters do not always equal 16 UTF-8 bytes. Some Unicode characters use more than one byte, so the program correctly checks the byte length rather than the character count.
8. Start the Tkinter event loop
window.mainloop()
•	mainloop() starts Tkinter’s event loop.
•	It keeps the window open and waits for events such as button clicks, typing and closing the window.
•	Without mainloop(), the GUI would not remain active and respond to user interaction.
9. Complete program workflow
Encryption workflow
1.	The user enters a plaintext message and a 16-byte secret key.
2.	The user clicks Encrypt.
3.	read_key() validates the key.
4.	The program reads the plaintext and encodes it as UTF-8 bytes.
5.	AES-EAX encrypts the message and generates a nonce and authentication tag.
6.	The program combines nonce + tag + ciphertext and Base64-encodes the result.
7.	The ciphertext is displayed in the ciphertext text box.
Decryption workflow
8.	The user enters the same secret key and pastes the Base64 ciphertext.
9.	The user clicks Decrypt.
10.	read_key() validates the key.
11.	The program Base64-decodes the pasted text into bytes.
12.	It extracts the nonce, authentication tag and ciphertext.
13.	AES-EAX decrypts the ciphertext and verifies the tag.
14.	The recovered bytes are decoded as UTF-8 and displayed as plaintext.
10. Practical test for the demonstration
Use a simple test to show that encryption and decryption work:
•	Plaintext: Hello World
•	Key: 1234567890123456 (exactly 16 ASCII bytes)
•	Click Encrypt. A Base64 ciphertext should appear. It will normally differ each time because a new nonce is generated.
•	Keep the same key, then click Decrypt using the ciphertext in the ciphertext box.
•	The plaintext box should display Hello World again.
Also demonstrate error handling by trying an empty plaintext box, an invalid-length key, and (if appropriate) a deliberately changed ciphertext.
11. Important concepts to know
Term / code	Meaning
AES	Advanced Encryption Standard; a symmetric encryption algorithm.
AES-128	AES using a 128-bit (16-byte) secret key.
Plaintext	The original readable message.
Ciphertext	The encrypted message.
Symmetric encryption	The same secret key is used for encryption and decryption.
EAX mode	An authenticated-encryption mode that provides confidentiality and authentication.
Nonce	A value used once with a particular key; it must be stored so it can be reused for decryption.
Authentication tag	A value used to verify that the encrypted data is authentic and has not been altered.
Base64	An encoding that represents binary data as text; it is not encryption.
encode()	Converts a string into bytes using a character encoding such as UTF-8.
decode()	Converts bytes into a string using a character encoding.
try / except	Runs code and handles specified errors.
return	Ends a function and optionally sends a value back.
None	Represents the absence of a value.
mainloop()	Keeps the GUI running and listening for user events.
12. Possible lecturer questions and answers
Q: What is AES?
A: AES stands for Advanced Encryption Standard. It is a symmetric encryption algorithm used to protect data.
Q: What is symmetric encryption?
A: It means the same secret key is used to encrypt and decrypt the information.
Q: Why does this program require 16 bytes?
A: Because the program uses AES-128, which requires a 128-bit key. 128 bits divided by 8 equals 16 bytes.
Q: Does AES support other key lengths?
A: Yes. AES supports 16, 24 and 32-byte keys, corresponding to 128, 192 and 256 bits.
Q: What is plaintext?
A: The original readable information before encryption.
Q: What is ciphertext?
A: The encrypted information produced by the encryption process.
Q: Why convert text into bytes?
A: The AES library operates on bytes, so the message and key must be represented as bytes.
Q: What is UTF-8?
A: A character encoding used to convert text into bytes and bytes back into text.
Q: What is Base64?
A: A way to encode binary data as text so it can be displayed, copied or transmitted. It does not provide security by itself.
Q: What is EAX mode?
A: An authenticated-encryption mode. It provides confidentiality and checks authenticity and integrity.
Q: What is a nonce?
A: A value used once with a particular key. It is included with the ciphertext because decryption needs the same nonce.
Q: What is the authentication tag for?
A: It allows the program to verify the encrypted data. If verification fails, decryption is rejected.
Q: Why use try and except?
A: To handle expected errors, such as malformed Base64 or failed authentication, and show a message instead of an unhandled crash.
Q: Why use command=encryption_btn rather than encryption_btn()?
A: The function is passed as a callback so Tkinter calls it when the user clicks the button. Parentheses would call it immediately.
Q: What does mainloop() do?
A: It keeps the GUI open and processes user events such as clicks and keyboard input.
13. Presentation script
Introduction
Good morning. Today I am presenting my AES Encryption and Decryption application, which I developed using Python. The application uses the Advanced Encryption Standard, also known as AES, to encrypt and decrypt messages.
Program structure
First, I imported the necessary libraries. I used Tkinter to create the graphical user interface, Base64 to encode encrypted binary data into readable text, and PyCryptodome to implement AES.
User interface
The interface contains three main sections. The first is the plaintext text box, where the user enters the original message. The second is the key input field, where the user enters the secret key. The third is the ciphertext text box, where encrypted messages are displayed or pasted for decryption.
Encryption
When the user clicks Encrypt, the program validates the secret key to ensure it is 16 bytes long. It then retrieves the plaintext and converts it into bytes using UTF-8 encoding. AES in EAX mode encrypts the message and generates a nonce and an authentication tag. The nonce, tag and ciphertext are combined and converted into Base64 text for display.
Decryption
When the user clicks Decrypt, the program retrieves the secret key and encrypted message. It decodes the Base64 data and separates the nonce, authentication tag and ciphertext. AES-EAX then decrypts and verifies the message. If verification succeeds, the decrypted bytes are converted into readable text using UTF-8 and displayed in the plaintext box.
Error handling
I included error handling for situations such as an invalid key, empty input, invalid ciphertext or failed authentication.
Conclusion
In conclusion, this application demonstrates AES encryption and decryption through a graphical user interface. It allows users to enter messages, encrypt them, and recover the original messages using the same secret key. Thank you.
14. Technical notes and improvements
The program is suitable for demonstrating the basic workflow, but these details are important:
•	Strict Base64 validation: base64.b64decode() is permissive by default. For stricter input checking, use base64.b64decode(encrypted_text, validate=True).
•	UTF-8 decoding error handling: In the supplied code, plaintext.decode('utf-8') is outside the try block. Therefore UnicodeDecodeError is listed in except but will not be caught there. Move the decode operation inside the try block if you want that exception handled.
•	Key entry: show='*' hides the key visually but does not protect it from memory inspection or insecure handling.
•	Password-derived keys: For a real application, do not normally use a human password directly as an AES key. Use a password-based key derivation function such as PBKDF2 or scrypt with a salt.
•	Nonce reuse: Never reuse the same EAX nonce with the same key. This program creates a new cipher object for each encryption, which generates a new nonce.
•	The program accepts 16 UTF-8 bytes, not necessarily 16 visible characters. Some characters require multiple bytes.
15. Quick revision summary
•	Tkinter builds the graphical interface.
•	The plaintext box accepts the original message.
•	The key field accepts the AES secret key and masks it visually.
•	read_key() checks that the key is exactly 16 bytes for AES-128.
•	UTF-8 encoding converts text into bytes for AES.
•	AES-EAX encrypts and authenticates the data.
•	The nonce and authentication tag are stored alongside the ciphertext.
•	Base64 makes the combined binary data displayable as text.
•	Decryption separates the stored data, decrypts it and verifies the tag.
•	UTF-8 decoding converts the recovered bytes back into readable text.
•	mainloop() keeps the GUI active.
