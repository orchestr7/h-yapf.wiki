Rule 1.1 A program block is indented by four spaces.	SAVE_INITIAL_INDENTS_FORMATTING	autoformatting
Rule 1.2 Do not simultaneously use spaces and tabs.	SAVE_INITIAL_INDENTS_FORMATTING	autoformatting
Rule 1.3 Tabs in new projects must be replaced with spaces.	SAVE_INITIAL_INDENTS_FORMATTING	autoformatting
Rule 1.4 Python files must use UTF-8 encoding.	SHOULD_HAVE_ENCODING_HEADER	warning
Rule 1.5 Only one statement can be written in a line.	DISABLE_SPLITTING_BY_SEMICOLON	autoformatting
Rule 1.6 A blank line must be added between mutually separated program blocks.	BLANK_LINES_AFTER_INDENTED_BLOCKS	autoformatting
Recommendation 1.7 Each line contains less than 80 characters to keep consistent with the Python standard library.	FORCE_LONG_LINES_WRAPPING, COLUMN_LIMIT	autoformatting
Rule 1.8 When more than two keywords, variables, and constants are used for peer operations, spaces must be added at the beginning and end of an operator among the preceding keywords, variables, and constants.	DEFAULT	autoformatting
Recommendation 1.9 If non-peer operations are performed for immediate operators (for example, "."), no spaces should be added after the immediate operators.	NO_SPACES_AROUND_SELECTED_BINARY_OPERATORS	autoformatting
Rule 1.10 Statements used for loading modules must be separated and written in one line.	SPLIT_SINGLE_LINE_IMPORTS	autoformatting
Rule 1.11 Imports are added after module comments and docstrings and before the global variable and constant declarations of a module.	AGGRESSIVELY_MOVE_ALL_IMPORTS_TO_HEAD	autoformatting
Recommendation 1.12 Do not import all members in a module by executing the "from xxx import *" statement. 	SHOULD_NOT_HAVE_WILDCARD_IMPORTS	warning
Recommendation 1.13 Use #!/usr/bin/env python in the Python file header that is directly executed in the Unix-like operating system to specify an interpreter.	FIX_SHEBANG_HEADER	autoformatting

Rules 2.1 Class and interface comments must be written in the next line of the line where the class declaration (class ClassName:) is located and indented by four spaces.	BLANK_LINE_BEFORE_CLASS_DOCSTRING, BLANK_LINE_BEFORE_MODULE_DOCSTRING	autoformatting
Rule 2.2 Common function comments are written in the next line of the line where the function declaration (def FunctionName(self):) is located and indented by four spaces.	BLANK_LINE_BEFORE_NESTED_CLASS_OR_DEF	autoformatting
Rule 2.3 Common attribute comments are written above the attribute declaration and have the same indentation as the declaration. Each inter-line comment should start with # and a space and should be separated by a space from its following text comment.	INSERT_SPACE_AFTER_HASH_CHAR	autoformatting
Rule 2.4 Module comments are written on top of a file and before imports and are not indented.	AGGRESSIVELY_MOVE_DOC_STRING_TO_HEAD, FORMAT_COPYRIGHT_DOC_STRING	autoformatting
Rule 2.5 If a document character string occupies more than one line, """ at the end of the string must be written in another line.	FORMAT_LAST_QUOTE_DOC_STRING	autoformatting
Rule 2.6 Comments must be made above and close to the described code and have the same indentation as the code.	SAVE_INITIAL_INDENTS_FORMATTING	autoformatting
Recommendation 2.11 Global variables should be commented in detail.	WARN_NOT_COMMENTED_GLOBAL_VARS	warning

Rule 3.1 A package or module name has a full meaning and is named by lower_with_under.	CHECK_MODULE_NAMING_STYLE	warning
Rule 3.2 A class name has a full meaning and is named by CapWords.	CHECK_CLASS_NAMING_STYLE	warning
Rule 3.3 A function, method, or function parameter has a full meaning and is named by lower_with_under.	CHECK_FUNC_NAMING_STYLE	warning
Rule 3.4 Variables are named in the style of lowercases and underscores (_), for example, lower_with_under. Constants are named in the style of uppercases and underscores (_), for example, CAPS_WITH_UNDER.	CHECK_VAR_NAMING_STYLE	warning


Recommendation 3.7 Recommended Naming Rule Table	
CHECK_MODULE_NAMING_STYLE,

CHECK_CLASS_NAMING_STYLE,

CHECK_FUNC_NAMING_STYLE,

CHECK_VAR_NAMING_STYLE  warning
	 	 
Rule 4.1 Compared with None, a value must use the operator "is" or "is not" instead of equal signs ("==").	WARN_INCORRECT_COMPARISON_WITH_NONE	warning


Recommendation 4.7 The function code should be encapsulated in functions or classes.	CHECK_SCRIPT_CODE_ENCAPSULATION	warning

Rule 4.14 Do not use duplicate names in irrelevant variables or concepts to avoid accidental assignment and incorrect reference.	WARN_REDEFINITION	warning

Rule 5.2 Do not capture all exceptions by executing the "except:" statement.	WARN_BARE_EXCEPT_CLAUSES	warning
Rule 5.3 The raise keyword that is not contained in the "except:" statement must have exceptions specified.	WARN_MISPLACED_BARE_RAISE	warning 
Recommendation 5.5 Do not use the "return" or "break" statement in the finally code block.	WARN_LOST_EXCEPTIONS	warning