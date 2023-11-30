
# Coding Conventions and Guidelines
## Author:  
_`Iffat Ara Sanzida (IA)`_

## Naming Convention

> _1. **General:**_
   - Avoid overly general or wordy names.
     - Bad Practice: `data_structure`, `my_list`, `info_map`, `dictionary_for_the_purpose_of_storing_data_representing_word_definitions`.
     - Good Practice: `user_profile`, `menu_options`, `word_definitions`.
   - When using CamelCase, capitalize all letters of an abbreviation (e.g., `HTTPServer`).

>_2. **Packages & Modules:**_
   - Package names in lowercase, use underscores for multiple words.
   - Prefer one-word names.

>_3. **Classes:**_


   - Follow PascalCase convention.<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/05ef34b3-328e-4ef7-ba3b-5807a43767bd)![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/37e6b1c2-b9e6-4f19-bc1c-d484bb3d7ac9)
     - Class model name: `ProductModel`.
     - Class form name: `signUpForm`, `productForm`.
     - Class model attribute: `m_productId`, `m_productName`.
     - Class form attribute: `f_productId`, `f_quantity`.

>_4. **Variables:**_
   - Instance and global variables in snake_case.
     - Example: `exam_roll`, `student_id`.
   - Non-public instance variables start with a single underscore.<br>![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/c4f082d1-faca-437a-8a82-d7943b5e3efe)


>_5. **Methods:**_
   - Method names in lowercase (single word) or snake_case (multiple words).<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/a192244b-a58d-4eba-a9f9-9ce0ce2ca536)
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/0d426d24-c90e-4697-89c0-438df5096fce)

   - Non-public methods start with a single underscore.

>_6. **Method Arguments:**_
   - Instance methods should have the first argument named 'self'.<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/c408cd2c-11de-4528-acd7-192fcb278067)


>_7. **Functions:**_
   - Function names in all lowercase (single word) or snake_case (multiple words).

>_8. **Constants:**_
   - Constant names fully capitalized, words separated by an underscore.

>_9. **Specific Names:**_
   - Use 'is' prefix for Boolean variables and methods (e.g., `isVisible`, `isOpen`).
   - Plural forms for collections (e.g., `values[]`).
   - 'n' prefix for variables representing a number of objects (e.g., `nPoints`, `nLines`).

## Code Layout

>_1. **Indentation:**_
   - Use 4 spaces per indentation level.
   - Prefer spaces over tabs.<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/c0e0bae9-962c-40db-ae25-c437be794744)


>_2. **Maximum Line Length and Line break:**_
   - Limit lines to a maximum of 79 characters.
   - Indent continued lines appropriately.
   - Permissible to break before or after a binary operator. For new code, Knuth’s style is suggested.<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/48588efa-cf0e-4b5d-8595-16edbf954779)


>_3. **Blank Lines:**_
   - Surround top-level functions and class definitions with two blank lines.
   - Method definitions inside a class have a single blank line.
   - Use blank lines sparingly to indicate logical sections.

>_4. **Whitespace in Expressions and Statements:**_
   - Avoid extraneous whitespace in various situations.
      * Immediately inside parentheses, brackets, or braces:<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/af4d2fc0-c3e4-406d-82e1-cf1fc36a90a5)
      * Between a trailing comma and the following close parenthesis:<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/23572c7d-1eba-46c7-9074-3fb8352cdc3a)
      * Immediately before a comma, semicolon, or colon:<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/c1cd88b2-7da8-4dd1-ab21-d12ce7608ece)
      -If operators with different priorities are used, consider adding whitespace around the operators with the lowest priority(ies). Use your own judgment; however, never use more than one space, and always have the same amount of whitespace on both sides of a binary operator:<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/8f2c3f3a-da0a-475e-a8fc-e60d7012eec5)



>_5. **Documentation String:**_
   - Write docstrings for all public modules, functions, classes, and methods.<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/0b1fa48e-fd70-4e77-9c93-23b32739dabc)

   - For one-liner docstrings, keep the closing `"""` on the same line.<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/301be346-7a91-4188-8bde-e281a52b01a8)


>_6. **Comments:**_
   - Comments that contradict the code are worse than no comments.
   - Keep comments up-to-date when the code changes.<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/991a3512-41c6-4eac-ad1e-cd581cb14380)


>_7. **Access Modifiers:**_
   - **Public Access Modifier:** The members of a class that are declared public are easily accessible from any part of the program. All data members and member functions of a class are public by default.
   - **Protected Access Modifier:** Data members of a class are declared protected by adding a single underscore ‘_’ symbol before the data member of that class.<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/554fe3e0-a06e-4a56-9e86-348298539c73)
   - **Private Access Modifier:** Data members of a class are declared private by adding a double underscore ‘__’ symbol before the data member of that class.<br>
![image](https://github.com/JU-High-Fives/Product-Management-System/assets/51289468/b7db3370-25b9-46d7-8869-144802ca3853)<br>

_References:_
- [PEP 8](https://peps.python.org/pep-0008/)
- [VisualGit Naming Convention](https://visualgit.readthedocs.io/en/latest/pages/naming_convention.html)
- [SWE Wiki Coding Standard](https://github.com/JU-CSE-27/swe-wiki/blob/master/resources/Updated_coding-standard.pdf)
- [Access Modifiers in Python](https://www.geeksforgeeks.org/access-modifiers-in-python-public-private-and-protected/)
