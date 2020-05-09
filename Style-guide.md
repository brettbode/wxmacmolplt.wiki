This is a bit dated, but overall still accurate.

Each editor has its strengths and weaknesses and often leads to differences in source code style. Large portions of the code base was developed before the widespread availability of the full C++ standard and STL. You should not emulate that code if you can avoid it! In order to keep the source code as consistent as possible please adhere to the guidelines below.
	▪	Use tabs instead of spaces for indentation (I generally set my tabs to equal 4 spaces, but you can set the to other values as long as everyone uses tabs)
	▪	Try to keep lines shorter than 80-100 characters (manual wrapping with indentation looks much better than auto-wrapped code).
	▪	Avoid directly accessing class variables outside of the class if an accessor function is provided.
	▪	Avoid the use of pointers to store dynamic arrays in classes. Try to use C++ STL functions (such as vector or string) instead.
	▪	Name #define constants with an initial 'k' or in all caps.
	▪	Prefer passing function arguments by value or by reference.
	▪	Use "const" where possible for both arguments and the overall function.
	▪	All string constants must be wrapped in _() so that they work in unicode builds.
	▪	Never pass a regular char string to wx! This will break in the unicode build. You must convert char strings to wxChar (or wxStrings).
	▪	Make data members private and provide accessor functions if needed.

In vim setup your tab size with "set ts=4" in your .vimrc file.