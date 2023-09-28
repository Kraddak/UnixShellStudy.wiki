I created this bash script when I was faced to a particular task at my previous job. The client needed to create and integrate new modules into their existing systems. In order to work with the client's system, these java projects needed to be binded with libraries and other third parties codes. These codes would then refer to the project class names, and the project name itself.

***

Unfortunately there wasn't an editor that would do this automatically, and therefore the fastest way to create a new module was to actually copy a previous existing one, delete unused stuff and changing names and all their references across the project... 
I therefore created [this script](https://github.com/Kraddak/UnixShellStudy/blob/master/renameClass.sh#L1) in order to do the renaming part of this process, which was needed any time a new module creation was desired.

***

The strategy for this code is pretty simple, we take a directory (the path is in $src), and we go through the all the files in subdirectories and modify every "original" strings with "substitutes". We need to be careful not to modify the paths, and since we are changing the names of directories too, we better start from the deepest level. Which basically means we go through the last directory, change contents (if needed), go a level up, change the directory name (if needed). This is why we are separating between the pathname, and the file name, and we are setting the for loop to go the opposite direction!
```bash
    exec 3< $src
    originals=( "old1" "old2")
    substitutes=("new1"  "new2")
    fileNames=( $(find "$src") )

    for ((i=${#fileNames[@]}-1; i>=0; i--)); do

        fileName="${fileNames[$i]/\/*\//}"    
        pathName="${fileNames[$i]/${fileName}/}"

        newfileName=$fileName
        
```

We look for every item in "originals", if "fileName" contains a substring of "original" then we put in place the corresponding string of "substitutes".
```bash
        for index in ${!original[@]}; do
            if [[ $fileName =~ ${original[$index]} ]]; then
                newfileName=${newfileName/${original[$index]}/${substitutes[$index]}}
            fi
        done
```

We can then modify the file name (if we have indeed found a substring).
```bash
        if [[ $pathName != $newpathName ]]; then
            echo " -> $fileName$newpathName"
            echo ""
            #echo ""
            mv ${fileNames[$i]} "$fileName$newpathName"
        fi
```

We can then repeat a similar process, but this time we are looking inside the files. We might want to look for different things in the files, and this is why we see the redeclaration of "originals" and "substitutes". We look for the strings in "originals", if they are contained in the file we substitute them with the one contained in "substitutes".
```bash
    for path in $(find "$src"); do
        if [[ -f "$path" ]]; then

            for index in "${!originals[@]}"; do

                tmp=$(grep "${originals[$index]}" "$path")

                if [[ $tmp =~ ${originals[$index]} ]]; then
                    echo "File: $path"
                    echo "Matched Line: $tmp"
                    echo " "
                    sed -i "s/${originals[$index]}/${substitutes[$index]}/g" "$path"
                fi
            done
        fi
    done

```
