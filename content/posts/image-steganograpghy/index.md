+++
date = '2026-10-11T10:00:00+05:00'
draft = false
featured = "featured2.jpeg"

title = 'How Image Steganograpghy differ from Cryptograpghy and its practical Implementation.'
showToc = true
description = 'Learn how image steganography hides secret data inside ordinary pictures, how common techniques like LSB encoding work, and how to detect hidden content.'
+++


### Types of Steganograpghy:
- Text steganography
- Image steganography
- Video steganography
- Audio steganography
- Network steganography

### What is Image Steganograpghy?
- **Stegano** means "Hiding" or "concealing"
- **grapghy** means "writing"

## 2. Crytopraphy vs Steganograpghy
| Cryptograpghy |  |Steganograpghy |
| :--- | :---: | :--- |
| It is a kind of known commuication | | It is a kind of hidden communication |
| Hides the meaning of commuication or message | | Hides the existance of a message |
| Visible to attackers || Invisible to attackers|
| An attacker intercepting a ciphertext, knows that "this is an encrypted message" like someone is Hiding something but he doesn't knows how to decrypted it.|| An attacker intercepting a stegotext , sees the stegotext an ordinary photo or file.
|Cryptograpghy  always needs a key. without the key, the ciphertext is useless.  || While in steganograpghy the key is optional but it can be added to strengthen it (extra layer) |



##  5. Commonly used tools for steganograpghy:


### i. Steghide:
Before installing steghide, Let's know what is actually steghide,
It is  a tool. Cybersecurity professionals, digital forensics investigators, and enthusiasts use it to conceal and extract sensitive information.

**Note : steghide doesn't suport PNG formate**
supoorted file types are:
- JPEG (.jpg, .jpeg)
- BMP (.bmp)
- WAV (.wav)
- AU (.au)

#### **Step 1: Install steghide**

- Linux
```
sudo apt install steghide
```
Enter your password and let the system install steghide.

#### **Step 2: Embedding the Secret Info into an image:**
- **cover Image:** save an image in your system with the supported file type. This image will hold the hidden data.
- **secret file or image:** So I generated a csv file of fake data from a website.  [dlptes](https://dlptest.com/) and saved it as `secret.csv` .

![dslptes_ss](/images/image-steganography/dlptes.png)

To hide any file inside an image we need to embed it behind the image by using the command given below.

**Basic syntax**
```
steghide embed -cf cover.jpg -ef secret.csv -sf stego.jpg
```
- -cf --> cover file(the file that will hold the hidden data), you can name it anything, as i did
- -ef --> Embedded file (the file that contains the secret info)
- sf ---> stego file ( file containing the hidden data)


For instance:
```
steghide embed -cf demo-org.jpeg -ef secret.csv -sf demo-stego.jpeg
```

![embeding](/images/image-steganography/steghide1.png)
#### **Step 3: extracting:**
After emebeding, we extract the data from the stegofile.
First, make a folder and copy the stegofile into it.
```
mkdir foldername
cp stego.jpeg /myfolder
```

![copying](/images/image-steganography/steghide2.png)


Here comes the main part: extracting the stegodata from embeded file.
- **Basic syntax**
```
steghide extract -sf <stego_file>

```

For example,
```
mkdir test
cp stego.jpeg test/
steghide extract -sf demo-stego.jpeg
```
![extact](/images/image-steganography/steghide3.png)

### ii. Stegseek:


```
cd ~/Downloads/test
wget https://github.com/danielmiessler/SecLists/raw/master/Passwords/Leaked-Databases/rockyou.txt.tar.gz
tar -xzf rockyou.txt.tar.gz
ls -la rockyou.txt

```


```
stegseek demo-mod.jpeg rockyou.txt

```






## Conclusion:
Cryptography hides the content of a message, while steganography hides its existence. LSB encoding and tools like Steghide make it easy to hide data in images, but tools like Stegseek and zsteg can often detect or extract it.

On its own, steganography is fragile, so the best approach is to encrypt first, then hide. Treat it as an extra layer of protection, not a replacement for encryption.