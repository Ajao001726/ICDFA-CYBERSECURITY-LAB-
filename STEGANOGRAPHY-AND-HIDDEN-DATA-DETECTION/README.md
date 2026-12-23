# STEGANOGRAPHY AND HIDDEN DATA ANALYSIS

## Practical Report: Examination, Embedding and Recovery of Hidden Data Using Steghide and StegSeek

---

## 1. STUDENT INFORMATION

| Particulars | Details |
|---|---|
| Student Name | MARIAM BLESSING AJAO |
| Registration Number | C11/26/FCDF/17166 |
| Course | Digital Forensics |
| Module | Module 8 – Steganography and Hidden Data Analysis |
| Operating System | Kali Linux |
| Working Directory | `~/ICDFA_Forensics_Lab/Module8_Steganography_MARIAM_AJAO` |
| Steghide Version | 0.6.0 |
| StegSeek Version | 0.6 |

---

## 2. INTRODUCTION

Steganography is the process of concealing information inside another file, such as an image, audio file or video, so that the existence of the hidden information is not immediately obvious.

Unlike encryption, which protects the contents of information by making it unreadable without the correct key, steganography focuses on hiding the existence of the information itself.

In digital forensics, steganography is important because individuals may use it to conceal information within ordinary-looking digital files. A forensic investigator may therefore need to examine digital media to identify, extract and verify hidden information.

This practical involved using Steghide and StegSeek on Kali Linux to embed a secret text file inside a BMP image, extract the hidden information, compare file hashes, examine hexadecimal data and conduct a controlled password-recovery test.

---

## 3. AIM OF THE PRACTICAL

The aim of this practical was to understand how information can be concealed inside digital images and how forensic tools can be used to extract and examine the hidden information.

### Objectives

The practical objectives were to:

1. Prepare the Kali Linux environment for steganography analysis.
2. Download and identify an original BMP carrier image.
3. Preserve the original image and create a separate working copy.
4. Create a secret evidence text file.
5. Embed the secret file into the BMP image using Steghide.
6. Extract the hidden file using the correct password.
7. Verify the recovered file using SHA-256 hashing.
8. Compare the original and stego image sizes and hashes.
9. Examine the image files using hexadecimal analysis with `xxd`.
10. Examine readable character sequences using `strings`.
11. Test password recovery using StegSeek and a controlled wordlist.

---

## 4. TOOLS AND TECHNOLOGIES USED

| Tool | Purpose |
|---|---|
| Kali Linux | Digital forensic examination environment |
| Steghide | Embedding and extracting hidden information |
| StegSeek | Testing password candidates against Steghide data |
| SHA-256 / sha256sum | File integrity verification |
| xxd | Hexadecimal examination of files |
| strings | Extracting readable character sequences |
| wget | Downloading the original BMP carrier image |
| mkdir | Creating directories |
| cp | Creating a working copy of the original image |
| stat | Examining file sizes and metadata |
| diff | Comparing the contents of two files |
| cat | Displaying text file contents |

---

## 5. WORKING DIRECTORY STRUCTURE

A dedicated working directory was created to organise the evidence, recovered files, hashes, logs, reports and screenshots.

```text
Module8_Steganography_MARIAM_AJAO/
│
├── evidence/
│   ├── original/
│   ├── recovered/
│   │   └── independent/
│   ├── secret_files/
│   ├── wordlists/
│   └── working/
│
├── hashes/
├── logs/
├── reports/
└── screenshots/
```

This structure helped keep the original evidence separate from working files and recovered information.

---

# PART A: PREPARATION AND IDENTIFICATION OF THE CARRIER IMAGE

## 6. Installing and Verifying the Required Tools

The first step was to install the required steganography tools on Kali Linux.

### Installing Steghide

Command:

```bash
sudo apt install steghide -y
```

The installed version was checked using:

```bash
steghide --version
```

**Result:** Steghide version 0.6.0 was successfully installed.

### Installing StegSeek

Command:

```bash
sudo apt install stegseek -y
```

The version was checked using:

```bash
stegseek --version
```

**Result:** StegSeek version 0.6 was successfully installed.

### Purpose

Steghide was required to hide and extract information from the BMP image, while StegSeek was required for the controlled password-recovery exercise.

---

## 7. Downloading the Original Carrier Image

The authorised BMP carrier image was downloaded from the instructor-provided GitHub repository.

Source:

`https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/steganography/_tower_original_image_for_lab.bmp`

Command:

```bash
wget -O evidence/original/_tower_original_image_for_lab.bmp "https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/steganography/_tower_original_image_for_lab.bmp"
```

**Result:**

The download was successful.

The original image was approximately 8.85 MB, with an exact file size of:

```text
9,277,494 bytes
```

### Identifying the Image

The following command was used:

```bash
file evidence/original/_tower_original_image_for_lab.bmp
```

The output identified the file as:

```text
PC bitmap, Windows 3.x format,
1365 x 2265 x 24,
resolution 2834 x 2834 px/m,
cbSize 9277494,
bits offset 54
```

### Interpretation

The examination confirmed that:

- The file was a BMP image.
- Its dimensions were 1365 × 2265 pixels.
- It used 24-bit colour depth.
- Its pixel data began at byte offset 54.
- Its file size was 9,277,494 bytes.

The image was suitable for the practical exercise.

---

## 8. Preserving the Original Image

To preserve the downloaded carrier image, a separate working copy was created.

Command:

```bash
cp evidence/original/_tower_original_image_for_lab.bmp evidence/working/tower_working.bmp
```

The SHA-256 hashes of the original and working copies were calculated:

```bash
sha256sum evidence/original/_tower_original_image_for_lab.bmp evidence/working/tower_working.bmp
```

Both files produced the same SHA-256 hash:

```text
6508bebb94bd8ec0833b9f85580cda4261d89632ddc89e7f9f7093b5e653c4db
```

The original image hash was also saved:

```bash
sha256sum evidence/original/_tower_original_image_for_lab.bmp > hashes/original_image_sha256.txt
```

### Interpretation

The matching SHA-256 values confirmed that the working copy was identical to the downloaded original image.

The original image was preserved, while the working copy was used for subsequent examination and steganography operations.

---

# PART B: CREATING THE SECRET EVIDENCE FILE

## 9. Creating the Secret Text File

A secret evidence text file was created for embedding inside the BMP carrier image.

File location:

```text
evidence/secret_files/secret.txt
```

The file contained the following information:

```text
ICDFA DIGITAL FORENSICS LAB

Student Name: MARIAM BLESSING AJAO

Evidence Message:
This is a controlled evidence note created to demonstrate
the use of steganography in digital forensic investigations.

Lab Confirmation:
This file was created specifically for the ICDFA
Steganography and Hidden Data Analysis practical.

Purpose:
To demonstrate how information can be concealed inside
a digital image and subsequently extracted and verified.
```

The file was checked using:

```bash
cat evidence/secret_files/secret.txt
```

Its size was confirmed using:

```bash
ls -lh evidence/secret_files/secret.txt
```

**Result:** The secret text file was successfully created with a size of 442 bytes.

---

## 10. Calculating the Secret File SHA-256 Hash

The SHA-256 hash of the secret file was calculated using:

```bash
sha256sum evidence/secret_files/secret.txt
```

**SHA-256 result:**

```text
bb25e2b5688f21d8f0838538d2596927b109fe21c5a174b043193187abd0fb8c
```

The hash was saved using:

```bash
sha256sum evidence/secret_files/secret.txt > hashes/secret_sha256.txt
```

### Interpretation

The SHA-256 hash provided a unique digital fingerprint for the secret file. This value was later used to verify the integrity of the recovered file.

---

# PART C: EMBEDDING THE SECRET FILE USING STEGHIDE

## 11. Preparing the Files for Embedding

Before embedding, the working carrier image and secret text file were checked.

Command:

```bash
ls -lh evidence/secret_files/secret.txt evidence/working/tower_working.bmp
```

The secret file was 442 bytes, while the BMP carrier image was 9,277,494 bytes.

The working image was used instead of modifying the preserved original image.

---

## 12. Embedding the Secret File

Steghide was used to embed the secret text file into the working BMP image.

The guided practical password was:

```text
1234
```

Command:

```bash
steghide embed -ef evidence/secret_files/secret.txt -cf evidence/working/tower_working.bmp -sf evidence/working/tower_stego_lab4.bmp -p 1234
```

### Explanation of the Command

| Option | Meaning |
|---|---|
| `embed` | Performs the embedding operation |
| `-ef` | Specifies the secret file to embed |
| `-cf` | Specifies the carrier image |
| `-sf` | Specifies the output stego image |
| `-p` | Supplies the password |

**Result:**

```text
embedding "evidence/secret_files/secret.txt" in "evidence/working/tower_working.bmp"... done
writing stego file "evidence/working/tower_stego_lab4.bmp"... done
```

The operation completed successfully.

The resulting stego image was saved as:

```text
evidence/working/tower_stego_lab4.bmp
```

### Calculating the Stego Image Hash

Command:

```bash
sha256sum evidence/working/tower_stego_lab4.bmp
```

**SHA-256 result:**

```text
d84be1f318e0a3ee85924b9ad59f9285e84ae022099a493bffed0cbd69570e1e
```

The hash was saved using:

```bash
sha256sum evidence/working/tower_stego_lab4.bmp > hashes/stego_image_sha256.txt
```

### Interpretation

The successful embedding operation demonstrated that Steghide could conceal the secret text file inside the BMP carrier image using a password.

The resulting image was the stego image, which contained the embedded information.

---

# PART D: EXTRACTING AND VERIFYING THE HIDDEN FILE

## 13. Extracting the Hidden File Using Steghide

After embedding, the hidden file was extracted from the stego image using the correct password.

The recovered file was saved inside:

```text
evidence/recovered/extracted_secret.txt
```

Command:

```bash
steghide extract -sf evidence/working/tower_stego_lab4.bmp -xf evidence/recovered/extracted_secret.txt -p 1234
```

### Explanation

| Option | Meaning |
|---|---|
| `extract` | Extracts hidden information |
| `-sf` | Specifies the stego image |
| `-xf` | Specifies the destination filename |
| `-p` | Supplies the correct password |

**Result:**

```text
wrote extracted data to "evidence/recovered/extracted_secret.txt".
```

The extraction was successful.

---

## 14. Examining the Recovered File

The recovered file was checked using:

```bash
ls -lh evidence/recovered/
```

Its contents were displayed using:

```bash
cat evidence/recovered/extracted_secret.txt
```

The recovered file contained the same evidence message as the original secret text file.

Both files had a size of 442 bytes.

---

## 15. Verifying the Recovered File Using SHA-256

The hashes of the original and recovered files were calculated together:

```bash
sha256sum evidence/secret_files/secret.txt evidence/recovered/extracted_secret.txt
```

Both files produced the same SHA-256 hash:

```text
bb25e2b5688f21d8f0838538d2596927b109fe21c5a174b043193187abd0fb8c
```

The verification results were saved using:

```bash
sha256sum evidence/secret_files/secret.txt evidence/recovered/extracted_secret.txt > hashes/extraction_verification.txt
```

### Additional File Comparison

The following command was used:

```bash
diff evidence/secret_files/secret.txt evidence/recovered/extracted_secret.txt
```

**Result:** The command produced no output.

### Interpretation

The matching SHA-256 hashes and the absence of differences from the `diff` command confirmed that the recovered file was identical to the original secret file.

This demonstrated successful extraction and integrity verification.

---

# PART E: COMPARING AND ANALYSING THE ORIGINAL AND STEGO IMAGES

## 16. Comparing the File Sizes

The original working image and stego image were compared using:

```bash
stat -c "%n : %s bytes" evidence/working/tower_working.bmp evidence/working/tower_stego_lab4.bmp
```

### Results

| Image | File Size |
|---|---:|
| Original working image | 9,277,494 bytes |
| Stego image | 9,277,494 bytes |

### Interpretation

Both images had the same file size.

This showed that the embedding operation did not increase the overall file size in this practical exercise.

However, identical file sizes do not mean that the contents of the images are identical.

---

## 17. Comparing the SHA-256 Hashes of Both Images

The hashes were calculated using:

```bash
sha256sum evidence/working/tower_working.bmp evidence/working/tower_stego_lab4.bmp
```

### Results

**Original working image:**

```text
6508bebb94bd8ec0833b9f85580cda4261d89632ddc89e7f9f7093b5e653c4db
```

**Stego image:**

```text
d84be1f318e0a3ee85924b9ad59f9285e84ae022099a493bffed0cbd69570e1e
```

The results were saved using:

```bash
sha256sum evidence/working/tower_working.bmp evidence/working/tower_stego_lab4.bmp > hashes/image_comparison_sha256.txt
```

### Interpretation

The SHA-256 hashes were different.

This confirmed that the original and stego image files were not identical, even though their file sizes were the same.

The difference was expected because the embedding operation modified the carrier image to accommodate the hidden information.

---

## 18. Hexadecimal Analysis Using xxd

The `xxd` utility was used to examine the hexadecimal contents of the original and stego images.

### Examining the Original Image

Command:

```bash
xxd -l 128 evidence/working/tower_working.bmp
```

### Examining the Stego Image

Command:

```bash
xxd -l 128 evidence/working/tower_stego_lab4.bmp
```

### Observations

The first 128 bytes of both images were examined.

The hexadecimal output showed that the initial bytes were identical.

Some important BMP header values observed included:

| Hexadecimal Value | Meaning |
|---|---|
| `42 4d` | BMP file signature (BM) |
| `36 00 00 00` | Pixel data begins at offset 54 |
| `28 00 00 00` | DIB header size of 40 bytes |
| `55 05 00 00` | Image width of 1365 pixels |
| `d9 08 00 00` | Image height of 2265 pixels |
| `18 00` | 24-bit colour depth |

### Interpretation

The first 128 bytes of both files were identical, showing that the BMP header and the examined initial data remained unchanged.

However, this did not mean that the entire files were identical. The different SHA-256 hashes confirmed that changes existed elsewhere in the files.

The hexadecimal examination helped demonstrate how a forensic investigator can inspect the internal structure of image files.

---

## 19. Strings Analysis

The `strings` utility was used to identify readable character sequences within the original and stego images.

### Original Image

Command:

```bash
strings evidence/working/tower_working.bmp | head -20
```

### Stego Image

Command:

```bash
strings evidence/working/tower_stego_lab4.bmp | head -20
```

The output from both commands contained character sequences derived mainly from the image data.

The first 20 lines did not reveal the secret evidence message directly.

### Saving the Results

The output was saved using:

```bash
strings evidence/working/tower_working.bmp | head -20 > logs/original_image_strings.txt
```

```bash
strings evidence/working/tower_stego_lab4.bmp | head -20 > logs/stego_image_strings.txt
```

### Interpretation

The strings examination demonstrated that readable character sequences can be extracted from digital image files.

However, the absence of the secret message in the first 20 lines did not prove that the image contained no hidden information.

The successful Steghide extraction demonstrated that the secret file was present even though it was not directly visible in the examined strings output.

---

# PART F: PASSWORD RECOVERY USING STEGSEEK

## 20. Creating a Controlled Wordlist

A small wordlist was created to test whether StegSeek could identify the password used during the guided embedding exercise.

The wordlist was saved as:

```text
evidence/wordlists/lab4_wordlist.txt
```

It contained the following password candidates:

```text
password
123456
admin
1234
welcome
qwerty
```

The wordlist was examined using:

```bash
cat evidence/wordlists/lab4_wordlist.txt
```

### Calculating the Wordlist Hash

Command:

```bash
sha256sum evidence/wordlists/lab4_wordlist.txt
```

**SHA-256 result:**

```text
779d5d6e3c091ea0b3620bfa7d3cba71c98cb0fdd2c61988a67e539837ce5e61
```

The hash was saved using:

```bash
sha256sum evidence/wordlists/lab4_wordlist.txt > hashes/wordlist_sha256.txt
```

---

## 21. Testing the Wordlist with StegSeek

StegSeek was used to test the password candidates against the guided stego image.

Command:

```bash
stegseek evidence/working/tower_stego_lab4.bmp evidence/wordlists/lab4_wordlist.txt
```

### Result

StegSeek successfully identified the correct password.

The output showed:

```text
StegSeek 0.6

[i] Found passphrase: "1234"
[i] Original filename: "secret.txt".
[i] Extracting to "tower_stego_lab4.bmp.out".
```

The recovered file was automatically extracted into the current working directory.

It was moved into the recovered evidence directory using:

```bash
mv tower_stego_lab4.bmp.out evidence/recovered/stegseek_recovered_secret.txt
```

---

## 22. Verifying the StegSeek-Recovered File

The recovered file was checked using:

```bash
ls -lh evidence/recovered/
```

The SHA-256 hashes of the original secret file and StegSeek-recovered file were compared using:

```bash
sha256sum evidence/secret_files/secret.txt evidence/recovered/stegseek_recovered_secret.txt
```

Both files produced the same hash:

```text
bb25e2b5688f21d8f0838538d2596927b109fe21c5a174b043193187abd0fb8c
```

The files were also compared using:

```bash
diff evidence/secret_files/secret.txt evidence/recovered/stegseek_recovered_secret.txt
```

**Result:** The command produced no output.

### Interpretation

StegSeek successfully identified the password `1234` from the controlled wordlist and extracted the hidden secret file.

The matching SHA-256 hashes and successful file comparison confirmed that the recovered file was identical to the original.

This demonstrated how a password-recovery utility can be used to test candidate passwords against a Steghide-protected image in an authorised forensic laboratory exercise.

---

# PART G: INDEPENDENT STEGANOGRAPHY EXERCISE

## 23. Introduction to the Independent Exercise

The independent exercise was completed to demonstrate my understanding of steganography without relying only on the guided secret file and password.

For this exercise, I created my own secret evidence note, selected my own password, embedded the note into the BMP carrier image, extracted it and created a custom password wordlist to test password recovery using StegSeek.

The original working BMP image was used as the carrier.

---

## 24. Creating the Independent Secret Note

A new text file was created:

```text
evidence/secret_files/mariam_blessing_ajao_hidden_note.txt
```

The file contained:

```text
ICDFA INDEPENDENT STEGANOGRAPHY PRACTICAL

Student Name: MARIAM BLESSING AJAO

What is Steganography?

Steganography is the process of hiding secret information
inside another digital file, such as an image, audio file
or video, without making the hidden information obvious.

Importance in Digital Forensics:

Steganography is important in digital forensics because
individuals may use it to conceal information within
ordinary-looking digital files.

A forensic investigator may need to examine digital
images and other media to identify and recover hidden data.

This file was created independently for the ICDFA
Module 8 Steganography practical.
```

The file contents were checked using:

```bash
cat evidence/secret_files/mariam_blessing_ajao_hidden_note.txt
```

**Result:** The independent secret note was successfully created with a size of 650 bytes.

---

## 25. Calculating the Independent Secret Note SHA-256 Hash

The SHA-256 hash was calculated using:

```bash
sha256sum evidence/secret_files/mariam_blessing_ajao_hidden_note.txt
```

**SHA-256 result:**

```text
6fb7bb5ddb61776dbd5b543ce045d95d99328af4293a1cfdf0b57d8311d75c4a
```

### Interpretation

The SHA-256 hash provided a digital fingerprint for the independent secret note. It was used as the reference value for verifying the recovered files.

---

## 26. Embedding the Independent Note Using Steghide

For the independent exercise, I selected the password:

```text
Mariam6202
```

The independent note was embedded into the working BMP carrier image.

Command:

```bash
steghide embed -ef evidence/secret_files/mariam_blessing_ajao_hidden_note.txt -cf evidence/working/tower_working.bmp -sf evidence/working/mariam_independent_stego.bmp -p Mariam6202
```

**Result:** Steghide successfully embedded the independent note and created the output image:

```text
evidence/working/mariam_independent_stego.bmp
```

### Calculating the Independent Stego Image Hash

Command:

```bash
sha256sum evidence/working/mariam_independent_stego.bmp
```

**SHA-256 result:**

```text
bc54cea420611dc962e5c107cb83011d6278b49ca8578cab2fca4d97f8619939
```

The hash was saved using:

```bash
sha256sum evidence/working/mariam_independent_stego.bmp > hashes/independent_stego_sha256.txt
```

### Interpretation

The successful embedding demonstrated that I could independently create a secret file and conceal it inside a BMP image using a password of my choice.

---

## 27. Extracting the Independent Hidden Note

The independent stego image was examined by extracting the hidden note with Steghide.

The recovered file was saved inside:

```text
evidence/recovered/independent/recovered_hidden_note.txt
```

Command:

```bash
steghide extract -sf evidence/working/mariam_independent_stego.bmp -xf evidence/recovered/independent/recovered_hidden_note.txt -p Mariam6202
```

**Result:**

```text
wrote extracted data to "evidence/recovered/independent/recovered_hidden_note.txt".
```

The extraction was successful.

The recovered file was checked using:

```bash
ls -lh evidence/recovered/independent/
```

The recovered file had a size of 650 bytes.

Its contents were examined using:

```bash
cat evidence/recovered/independent/recovered_hidden_note.txt
```

The output showed the same independent evidence note that had originally been embedded.

---

## 28. Verifying the Independent Extraction Using SHA-256

The original independent note and Steghide-recovered note were compared:

```bash
sha256sum evidence/secret_files/mariam_blessing_ajao_hidden_note.txt evidence/recovered/independent/recovered_hidden_note.txt
```

Both files produced the same SHA-256 hash:

```text
6fb7bb5ddb61776dbd5b543ce045d95d99328af4293a1cfdf0b57d8311d75c4a
```

The files were also compared using:

```bash
diff evidence/secret_files/mariam_blessing_ajao_hidden_note.txt evidence/recovered/independent/recovered_hidden_note.txt
```

**Result:** The command produced no output.

### Interpretation

The matching SHA-256 hashes and absence of differences confirmed that the independent note was extracted correctly and that the recovered file was identical to the original.

---

## 29. Creating a Custom Independent Wordlist

A custom password wordlist was created for the independent StegSeek test.

The wordlist was saved as:

```text
evidence/wordlists/mariam_custom_wordlist.txt
```

It contained five password candidates:

```text
Password385
Ajao9909
Mariam1080
Mariam6202
digital2312
```

The contents were checked using:

```bash
cat evidence/wordlists/mariam_custom_wordlist.txt
```

### Calculating the Custom Wordlist Hash

Command:

```bash
sha256sum evidence/wordlists/mariam_custom_wordlist.txt
```

**SHA-256 result:**

```text
104cd0c929456825274d0e6dfbf9f9bd508fe49f3524c58a8a42aea740ba0910
```

The hash was saved:

```bash
sha256sum evidence/wordlists/mariam_custom_wordlist.txt > hashes/independent_wordlist_sha256.txt
```

### Interpretation

The custom wordlist contained five candidate passwords, including the password used during the independent embedding exercise.

It was created to test whether StegSeek could identify the correct password from the supplied candidates.

---

## 30. Testing the Independent Wordlist Using StegSeek

StegSeek was used to test the custom wordlist against the independent stego image.

Command:

```bash
stegseek evidence/working/mariam_independent_stego.bmp evidence/wordlists/mariam_custom_wordlist.txt
```

### Result

StegSeek successfully identified the correct password.

The output showed:

```text
StegSeek 0.6

[i] Found passphrase: "Mariam6202"
[i] Original filename: "mariam_blessing_ajao_hidden_note.txt".
[i] Extracting to "mariam_independent_stego.bmp.out".
```

The result confirmed that StegSeek identified the password used during the independent embedding exercise.

---

## 31. Moving and Verifying the StegSeek-Recovered Independent Note

StegSeek automatically extracted the file into the current working directory.

The recovered file was moved into the independent recovery folder:

```bash
mv mariam_independent_stego.bmp.out evidence/recovered/independent/stegseek_recovered_hidden_note.txt
```

The recovered files were listed:

```bash
ls -lh evidence/recovered/independent/
```

The directory contained:

```text
recovered_hidden_note.txt
stegseek_recovered_hidden_note.txt
```

Both files had a size of 650 bytes.

### SHA-256 Comparison

The original independent note and StegSeek-recovered file were compared:

```bash
sha256sum evidence/secret_files/mariam_blessing_ajao_hidden_note.txt evidence/recovered/independent/stegseek_recovered_hidden_note.txt
```

Both files produced the same SHA-256 hash:

```text
6fb7bb5ddb61776dbd5b543ce045d95d99328af4293a1cfdf0b57d8311d75c4a
```

### File Comparison

The files were also compared:

```bash
diff evidence/secret_files/mariam_blessing_ajao_hidden_note.txt evidence/recovered/independent/stegseek_recovered_hidden_note.txt
```

**Result:** The command produced no output.

The verification record was saved using:

```bash
sha256sum evidence/secret_files/mariam_blessing_ajao_hidden_note.txt evidence/recovered/independent/stegseek_recovered_hidden_note.txt > hashes/independent_stegseek_verification.txt
```

### Interpretation

StegSeek successfully identified the independent password `Mariam6202` from the five-password custom wordlist.

The recovered file was identical to the original independent note because both files produced the same SHA-256 hash and the `diff` command returned no differences.

This confirmed successful independent password recovery and file verification.

---

# 32. INDEPENDENT EXERCISE FINDINGS

The following findings were recorded during Part G:

1. An independent secret note of 650 bytes was successfully created.
2. The note was embedded into a BMP image using Steghide.
3. The selected password was `Mariam6202`.
4. The independent stego image was successfully created.
5. The independent note was successfully extracted using Steghide.
6. The original and Steghide-recovered independent notes produced identical SHA-256 hashes.
7. A custom wordlist containing five password candidates was created.
8. StegSeek successfully identified the independent password `Mariam6202`.
9. The independent note recovered by StegSeek was identical to the original note, as confirmed by matching SHA-256 hashes and a successful `diff` comparison.

---

# 33. SUMMARY OF IMPORTANT SHA-256 RESULTS

The following table summarises the important hash values obtained during Parts A–G.

| Evidence File | SHA-256 Hash |
|---|---|
| Original carrier image | `6508bebb94bd8ec0833b9f85580cda4261d89632ddc89e7f9f7093b5e653c4db` |
| Original secret file | `bb25e2b5688f21d8f0838538d2596927b109fe21c5a174b043193187abd0fb8c` |
| Stego image | `d84be1f318e0a3ee85924b9ad59f9285e84ae022099a493bffed0cbd69570e1e` |
| Guided wordlist | `779d5d6e3c091ea0b3620bfa7d3cba71c98cb0fdd2c61988a67e539837ce5e61` |
| Steghide-recovered secret file | `bb25e2b5688f21d8f0838538d2596927b109fe21c5a174b043193187abd0fb8c` |
| StegSeek-recovered secret file | `bb25e2b5688f21d8f0838538d2596927b109fe21c5a174b043193187abd0fb8c` |
| Independent secret note | `6fb7bb5ddb61776dbd5b543ce045d95d99328af4293a1cfdf0b57d8311d75c4a` |
| Independent stego image | `bc54cea420611dc962e5c107cb83011d6278b49ca8578cab2fca4d97f8619939` |
| Independent custom wordlist | `104cd0c929456825274d0e6dfbf9f9bd508fe49f3524c58a8a42aea740ba0910` |
| Independent Steghide-recovered note | `6fb7bb5ddb61776dbd5b543ce045d95d99328af4293a1cfdf0b57d8311d75c4a` |
| Independent StegSeek-recovered note | `6fb7bb5ddb61776dbd5b543ce045d95d99328af4293a1cfdf0b57d8311d75c4a` |

---

# 34. SCREENSHOT EVIDENCE

The following screenshots document the practical activities and results.

| Screenshot | Description |
|---|---|
| `02_Tool_Installation_Verification.png` | Installation and verification of Steghide and StegSeek |
| `03_Original_Carrier_Image_Identification.png` | Identification of the downloaded BMP image |
| `04_Original_Image_Preservation.png` | Original and working image hash comparison |
| `05_Secret_Evidence_File.png` | Creation and contents of the secret evidence file |
| `06_Secret_File_SHA256.png` | SHA-256 hash of the original secret file |
| `07_Steghide_Embedding.png` | Successful embedding operation |
| `08_Stego_Image_SHA256.png` | SHA-256 hash of the stego image |
| `09_Steghide_Extraction.png` | Successful extraction using Steghide |
| `10_Extraction_Hash_Verification.png` | Verification of the original and recovered secret files |
| `11_Original_and_Stego_Image_Hash_Comparison.png` | Comparison of original and stego image hashes |
| `12_Original_Image_Hexadecimal_Analysis.png` | Hexadecimal examination of the original image |
| `13_Stego_Image_Hexadecimal_Analysis.png` | Hexadecimal examination of the stego image |
| `14_Strings_Analysis_Original_and_Stego.png` | Strings examination of both images |
| `15_Guided_Wordlist.png` | Contents of the guided password wordlist |
| `16_Guided_StegSeek_Result.png` | Successful password recovery using StegSeek |
| `17_StegSeek_Recovery_Hash_Verification.png` | SHA-256 verification of the StegSeek-recovered file |
| `18_Independent_Steganography_Embedding.png` | Creation and embedding of the independent secret note |
| `19_Independent_Steganography_Extraction.png` | Successful extraction of the independent note using Steghide |
| `20_Independent_Extraction_Hash_Verification.png` | SHA-256 verification of the independent Steghide extraction |
| `21_Independent_StegSeek_Password_Recovery.png` | StegSeek identification of the independent password |
| `22_Independent_StegSeek_Hash_Verification.png` | Verification of the independent StegSeek-recovered note |


---

# 35. FINDINGS AND OBSERVATIONS

The following findings were recorded during Parts A–G:

1. The original carrier image was successfully downloaded and identified as a 24-bit BMP image.
2. A working copy was created, and its SHA-256 hash matched the original image.
3. A secret evidence text file of 442 bytes was successfully created.
4. Steghide successfully embedded the secret file into the BMP carrier image using the password `1234`.
5. The resulting stego image had the same file size as the original working image, but a different SHA-256 hash.
6. The hidden file was successfully extracted using Steghide.
7. The original and recovered secret files had identical SHA-256 hashes.
8. The `diff` command produced no output when comparing the original and recovered files.
9. Hexadecimal analysis showed that the first 128 bytes of the original and stego images were identical.
10. The first 20 lines examined using `strings` did not directly reveal the secret message.
11. StegSeek successfully recovered the password `1234` using the controlled wordlist.
12. The file recovered by StegSeek was verified against the original secret file and produced an identical SHA-256 hash.
13. An independent secret note of 650 bytes was successfully created.
14. The note was embedded into a BMP image using Steghide.
15. The selected password was `Mariam6202`.
16. The independent stego image was successfully created.
17. The independent note was successfully extracted using Steghide.
18. The original and Steghide-recovered independent notes produced identical SHA-256 hashes.
19. A custom wordlist containing five password candidates was created.
20. StegSeek successfully identified the independent password `Mariam6202`.
21. The independent note recovered by StegSeek was identical to the original note, as confirmed by matching SHA-256 hashes and a successful `diff` comparison.

---

# 36. CONCLUSION

Parts A–G of Steganography and Hidden Data Analysis practical were successfully completed using Kali Linux.

The exercise demonstrated how Steghide can be used to conceal information inside a BMP image and how the hidden information can subsequently be extracted using the correct password.

The practical also demonstrated the importance of forensic verification through SHA-256 hashing and file comparison. The matching hashes confirmed that the recovered secret file was identical to the original file.

The comparison of the original and stego images showed that two image files can have the same file size while producing different SHA-256 hashes. Hexadecimal and strings analysis also provided practical experience in examining the internal contents of digital image files.

Finally, StegSeek successfully identified the guided password from the controlled wordlist and recovered the embedded file.

Overall, the exercise improved my understanding of steganography, hidden-data recovery, password testing and evidence integrity verification in digital forensic investigations.

---

## 37. REFERENCES

1. Instructor-provided steganography laboratory image: Frank W. Xu, Digital Forensics Lab, GitHub repository.
2. Steghide documentation and command-line utility.
3. StegSeek – Steghide password recovery utility.
4. Kali Linux tools and GNU Coreutils documentation.

---

**END OF REPORT**

**Student:** MARIAM BLESSING AJAO  
**Registration Number:** C11/26/FCDF/17166  
**Practical:** Steganography and Hidden Data Analysis
**Completed Sections:** Parts A, B, C, D, E, F and G
