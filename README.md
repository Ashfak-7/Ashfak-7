# Hi, I'm Ashfak 👋

🎓 B.Tech Artificial Intelligence & Data Science Student

💻 Exploring AI, ML & Software Development.

### Connect with me
- LinkedIn: www.linkedin.com/in/ashfak7
- GitHub: www.github.com/Ashfak-7

### Technologies I'm exploring
- Python
- C
- SQL
- Unreal Engine
- Cloud Computing
- Database Management System
- Web Application development

### Projects

#### Passward Generator

Password Generator that generates strong, random passwords based on the length and character types you choose.

We'll use Python's built-in secrets module. It is designed for generating secure random values.

##### code

```python

import secrets
import string

print("===== PASSWORD GENERATOR =====")

length = int(input("Enter password length: "))

include_numbers = input("Include numbers? (yes/no): ").lower()
include_symbols = input("Include symbols? (yes/no): ").lower()

characters = string.ascii_letters

if include_numbers == "yes":
    characters += string.digits

if include_symbols == "yes":
    characters += string.punctuation

if length < 1:
    print("Password length must be at least 1.")
elif not characters:
    print("No characters selected.")
else:
    password = ''.join(secrets.choice(characters) for _ in range(length))
    print("\nYour generated password is:", password)
```
##### output

```
===== PASSWORD GENERATOR =====

Enter password length: 12
Include numbers? (yes/no): yes
Include symbols? (yes/no): yes

Your generated password is: aB7@kP2#mQ9!
```

### NPTEL Cloud Computing Certification

<img width="1327" height="938" alt="image" src="https://github.com/user-attachments/assets/593a2ccf-950c-4e2f-8d1a-69e94ec8f3b6" />


