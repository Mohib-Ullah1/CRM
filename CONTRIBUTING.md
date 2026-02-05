# Welcome to Django-CRM!

## Thank you for your interest in contributing to the project! 

### Contribution opportunities
Code contributions are not the only way to help the project. There are many opportunities to support and contribute:

- Please support the project, it will also be a valuable help for the project.
- Submit issues about bugs or desired new features.
- Improving CRM Documentation and help pages.
- Take part in the development of the CRM website.
- Localization - the creation of a new or improvement of an existing translation (in context) of the CRM interface:

  <details>
    <summary>How to add a new language or improve the existing translation?</summary>
    Activate a virtual environment (if used) and install the necessary package:  
  
    - Install Rosetta:

      ```cmd
      pip install django-rosetta
      ```

    - Add the following to the `INSTALLED_APPS` list in the `local_settings.py` (if used) or `settings.py` file:

      ```python
      'rosetta',
      ```
      
      Add a new language (if necessary).

      ```python
      LANGUAGES = [
          ("<locale_name>", _("<language_name>")),
          ("en", _("English")),
      ]
      ```
      A locale name, either a language specification of the form **ll** or a combined language and country specification of the form **ll_CC**.  
    
     - Run the following command to create a new language file or update an existing one:
    
      ```cmd
      python manage.py makemessages -l <locale_name>
      ```

    - Run Django server:
        ```cmd
      python manage.py runserver --settings=webcrm.local_settings
      ```

    - Go to the Rosetta page:
        ```cmd
      http://127.0.0.1:8000/rosetta/
      ```

    - Select the language and start translating.

    - After completing the translation, run the following command to compile the translation files:

      ```cmd
      python manage.py compilemessages
      ```

  </details>

### Writing Code

The Django-CRM project aims to deliver high-level CRM software while keeping it easy to customize, develop, and maintain.  
To achieve this, it follows a key principle: leverage Django's built-in capabilities whenever possible.  
There are at least two good reasons to do so:

1. **Simplicity**: Django's built-in features are well-documented, tested, and understood by the Django community.
2. **Maintainability**: Using Django's conventions makes the codebase easier to understand and maintain.

Making it more convenient and understandable for a wide audience of users.  
But now we are also ready to add new features.

- It's easier to start by working with issues marked with a "good first issue" label. They are supplied with instructions.
- Create a draft PR when starting work on bigger changes for discussion and assistance.

### Updating Test Permissions

When making changes that affect user permissions or app structures in the admin interface, update the expected data in `tests/main_menu_data.py` rather than modifying the test logic. This file contains `DATA` (for user roles) and `ADMIN_DATA` (for admin roles) dictionaries that define the expected app and model permissions for each role. Keeping this data centralized ensures tests remain maintainable and focused on validation.

For example, if a new permission is added or removed for a model, update the corresponding entries in these dictionaries to match the actual behavior.

> [!IMPORTANT]
> 1. This project follows standard development practices - anything in the main branch should be deployable.  
> **Run tests before making changes!**  
> 
> ```cmd
>   python manage.py test tests/ --noinput
> ```