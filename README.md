# Random-1
import random
import string

def generate_password(length=16):
    characters = string.ascii_letters + string.digits + "!@#$%^&*()"
    password = ''.join(random.choice(characters) for _ in range(length))
    return password

def main():
    print("=== Random Password Generator ===")
    
    try:
        length = int(input("Enter password length: "))
        if length < 4:
            print("Password length should be at least 4.")
            return
    except ValueError:
        print("Please enter a valid number.")
        return

    password = generate_password(length)
    print("\nGenerated Password:")
    print(password)

if __name__ == "__main__":
    main()
    password-generator/
│── main.py
│── README.md
│── LICENSE
<html></html>
