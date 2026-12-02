<img width="820" height="592" alt="Screenshot 2026-12-03 013500" src="https://github.com/user-attachments/assets/d76ef83c-4e88-4327-868e-95d3bb63b894" /># Detecting-steganography-with-tools-like-StegExpose-analyzing-file-signatures
## AIM:
To detect hidden data using steganography detection tools like StegExpose and analyze file signatures for authenticity and manipulation.
## Requirements:
- **Operating System:** Linux / Windows
- **Tools:**
    - StegExpose (Java-based tool)
    - Hex Editor (e.g., xxd, HxD)
    - File command (Linux) or TrID (Windows)
- **Sample files:**
    - Suspected stego files (.jpg, .png, .wav)
    - Clean reference files
## ARCHITECTURE DIAGRAM:
```mermaid
flowchart TD
    A[Input File: JPG/PNG/WAV] --> B[File Signature Analysis]
    B --> C{Signature Match?}
    C -- Yes --> D[Pass to StegExpose]
    C -- No --> E[File Tampered / Mismatch]
    D --> F[StegExpose Detection: Suspicious or Clean]
    F --> G[Report Findings]
```

## DESIGN STEPS:
### Step 1:
Install StegExpose or use the JAR version to detect steganography in image files.

### Step 2:
Run StegExpose on a directory of suspected image files using the command:

### Step 3:
Analyze file signatures using tools like file, binwalk, or xxd to check for inconsistencies or embedded content.

## PROGRAM:
**Check file type**
```bash
file suspect.jpg
```
or view magic bytes:
```
xxd suspect.jpg | head
```
**Run StegExpose**
```bash
java -jar StegExpose.jar suspect.jpg
```
## OUTPUT:
List of Images with Steganography Detection Scores and File Signature Details
<img width="820" height="592" alt="Screenshot 2026-12-03 013500" src="https://github.com/user-attachments/assets/3a53459e-d7e1-49e7-943f-209bf682d96b" />
<img width="812" height="521" alt="Screenshot 2026-12-03 013548" src="https://github.com/user-attachments/assets/36ecb251-5109-413c-b99f-f3dfb807fe2a" />
<img width="682" height="207" alt="Screenshot 2026-12-03 013615" src="https://github.com/user-attachments/assets/969755b2-3b57-4915-8128-048842b0d56f" />

## RESULT:
Hidden data was successfully detected and file signatures were analyzed for irregularities.
