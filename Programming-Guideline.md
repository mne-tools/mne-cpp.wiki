# Coding Conventions & Style

## Template Class Headers and Source files
Please see the TemplateClass header and source files in [mne-cpp/tools/coding_conventions/Template_Class](https://github.com/mne-tools/mne-cpp/tree/master/tools/coding_conventions/Template_Class) for more details on coding conventions and style.

## Naming Conventions

| Object        | Rule                 | 
| ------------- |----------------------|
| Namespaces    | MYNAMESPACE          |
| Classes       | MyClass              |
| Member functions     | myFunction           |
| Member variables       | m_typeMeaningfulName |

## Readability & Understandability

- Avoid complex & condensed expressions
- use meaningful variable names

# Using Doxygen
Please use DoxyGen as shown in the TemplateClass header and source files in [mne-cpp/tools/coding_conventions/Template_Class](https://github.com/mne-tools/mne-cpp/tree/master/tools/coding_conventions/Template_Class). Don't forget to change the documentation header in the header and source file. It should always include the file's and your name (E-Mail adress). Also add the current date and all other necessary descriptions.

# Commit Policy 
1. If you add new functions/classes ensure everything is documented properly.
2. All code should follow the Coding Conventions & Style.
3. Write new unit tests for the bugs you fixed or functionality you added. 
4. **Commit often!** In particular: Make atomic commits. That means that each commit should contain exactly one self-contained change - do not mix unrelated changes, and do not create inconsistent states. Never "hide" unrelated fixes in bigger commits. 
5. Use the [WIP] flag to indicate ongoing work commits.
5. Write descriptive commit messages. Make them self-contained, so people do not have to research the historical context to make sense of them. 
6. And most importantly: use your brain :)