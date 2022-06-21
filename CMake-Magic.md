The phrase "Build systems are to be treated with Religious Sentiment" is as true as a "Supply/Demand" model to a bourgeois economist, generating confronting comparisons to a capitalist, and sense of irrelevant (read misplaced) moral policing to a forum moderator. 

Personally I love CMake because of its "platform independence" morals (intersected only by Microsoft's stubborn adolescence (?)), apt specialized control for desired outcomes, and FOSS.  This page is dedicated to eliciting some of the adorable features of CMake which are indispensable for Karma.

_Wish #1_: All the code/header files be organized in the same hierarchical fashion in the generated IDE project files, as they are actually organized in the repository project.

The snippet for [collection by wildcard](https://github.com/ravimohan1991/KarmaEngine/blob/63c9a86d8efd29025c2c21f5231130b4a09f8b1f/Karma/CMakeLists.txt#L153-L162) globally (within the ```KarmaEngine``` library scope) groups the files into Header/Source files (MSVC and XCode) like so

![image](https://user-images.githubusercontent.com/2173654/174685329-e4873176-97e4-4a36-9492-4f5d9731a62f.png)

which becomes a mixed nuisance for my style of development (Qt has its own separate graceful way of organization though). But given I shall be developing on and for Windows and MacOS, I better make my own arrangements.  This is where CMake's awesome malleability (a form of control) comes for rescue!  Based on a fishing expedition, I found a snippet on web ([this](https://https_blog.audio-tk.com/?url=https%3A%2F%2Fblog.audio-tk.com%2F2015%2F09%2F01%2Fsorting-source-files-and-projects-in-folders-with-cmake-and-visual-studioxcode) work) which I shall bring to Wiki's light
```C#
MACRO(SOURCE_GROUP_BY_FOLDER Target)
    SET(SOURCE_GROUP_DELIMITER "/")
    SET(Last_Dir "")
    SET(Files "")
    message(STATUS "Organizing files by same, project directory hierarchy.")
    FOREACH(File ${CPPFILES} ${HEADERFILES})
        FILE(RELATIVE_PATH Relative_File "${PROJECT_SOURCE_DIR}/${Target}" ${File})
        GET_FILENAME_COMPONENT(Dir "${Relative_File}" PATH)
        IF (NOT "${Dir}" STREQUAL "${Last_Dir}")
            IF (Files)
                SOURCE_GROUP("${Last_Dir}" FILES ${Files})
            ENDIF (Files)
            SET(Files "")
        ENDIF (NOT "${Dir}" STREQUAL "${Last_Dir}")
        SET(Files ${Files} ${File})
        SET(Last_Dir "${Dir}")
    ENDFOREACH(File)
    IF (Files)
        SOURCE_GROUP("${Last_Dir}" FILES ${Files})
    ENDIF (Files)
ENDMACRO(SOURCE_GROUP_BY_FOLDER)
```  
We then have desirable result as per our vision

![image](https://user-images.githubusercontent.com/2173654/174687009-70534f0f-b385-435d-88fa-6847a4002c95.png)

The algorithm is chalked in the following pseudo-code

![image](https://user-images.githubusercontent.com/2173654/174701525-c145639b-1677-4226-b8c3-003f9855b5aa.png)

 