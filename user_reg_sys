registered_users = []
failed_registrations = []

def validate_name(name):
    """Validates input name. Rejects names shorter than 3 characters or containing numbers or special characters.""" 
    if len(name) < 3:
        return False, "Error: Username must contain at least 3 characters."
    if any(char.isdigit() for char in name):
        return False, "Error: Username cannot contain numbers."
    if any(not char.isalnum() and not char.isspace() for char in name):
        return False, "Error: Username cannot contain special characters."
    else:
        return True, "Valid username."
    
def validate_email(email):
    """Validates a provided email address is valid. Only accepts .com, .net, and .gov domains."""
    at_position = email.find("@")
    valid = (
        email.count("@") == 1
        and at_position > 0
        and at_position < len(email) - 1
        and email[at_position + 1] != "."
        and email.endswith((".com", ".net", ".gov"))
        and ".." not in email
    )
    if not valid:
        return False, "Error: Invalid email address. Please check your email."
    return True, "Valid email address."

def validate_password(password):
    """Validates given password. Will return any errors with password."""
    errors = []
    if len(password) < 8:
        errors.append("Error: Password must be at least 8 characters long.")
    if not any(char.isupper() for char in password):
        errors.append("Error: Password must contain at least one uppercase letter.")
    if not any(char.isdigit() for char in password):
        errors.append("Error: Password must contain at least one number.")
    if errors:
        return False, errors
    return True, "Password is valid."

def validate_user_data(name, email, password):
    """Runs validation functions, returns error if any fail validation."""
    valid_name, name_message =  validate_name(name)
    if valid_name is False:
        raise ValueError(name_message)
    valid_email, email_message = validate_email(email)
    if valid_email is False:
        raise ValueError(email_message)
    valid_password, password_message = validate_password(password)
    if valid_password is False:
        raise ValueError("\n".join(password_message))
    return True

def create_user_account(name, email, password):
   """Validates new user and appends to registered_users"""
   new_user = {"user_name":name, "user_email":email, "user_password":password, "user_status":"active"}
   try:
        validate_user_data(name, email, password)

        if any(user["user_email"] == email for user in registered_users):
            raise ValueError("Error: Email already registered.")
        
        registered_users.append(new_user)
        return new_user
   except ValueError as error:
       failed_registrations.append({"email":email,"error":str(error)})
       print(error)
       return False

name = input("Enter your username: ")
email = input("Enter your email: ")
password = input("Enter your password: ")

result = create_user_account(name, email, password)

if result:
    print("Registration successful!")
    print(result)
else:
    print("Registration failed.")

print("=================================================")
print(f"Registered Users: {registered_users}")
print("=================================================")
print(f"Failed Registrations: {failed_registrations}")