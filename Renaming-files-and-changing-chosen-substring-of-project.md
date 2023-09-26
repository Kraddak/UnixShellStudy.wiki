I created this bash script when I was faced to a particular task at my previous job. The client needed to create and integrate new modules into their existing systems. In order to work with the client's system, these java projects needed to be binded with libraries and other third parties codes. These codes would then refer to the project class names, and the project name itself.

***

Unfortunately there wasn't an editor that would do this automatically, and therefore the fastest way to create a new module was to actually copy a previous existing one, delete unused stuff and changing names and all their references across the project... 
I therefore created [this script](https://github.com/Kraddak/UnixShellStudy/blob/master/renameClass.sh#L1) in order to do the renaming part of this process, which was needed any time a new module creation was needed.



```bash
#!/bin/bash

src='/tmp/project'

# Select the names to change
original=( "old1" "old2")
substitutes=("new1"  "new2")

exec 3< $src

fileNames=( $(find "$src") )

for ((i=${#fileNames[@]}-1; i>=0; i--)); do

    right="${fileNames[$i]/\/*\//}"    
    left="${fileNames[$i]/${right}/}"

    newRight=$right
    
    echo ${fileNames[$i]}

    for index in ${!original[@]}; do
        if [[ $right =~ ${original[$index]} ]]; then
            newRight=${newRight/${original[$index]}/${substitutes[$index]}}
        fi
    done

    if [[ $right != $newRight ]]; then
        echo " -> $left$newRight"
        echo ""
        #echo ""
        mv ${fileNames[$i]} "$left$newRight"
    fi

done

#######################################################################################

original=("old1" "old2")
substitutes=("new1" "new2")

for path in $(find "$src"); do
    if [[ -f "$path" ]]; then

        for index in "${!original[@]}"; do

            tmp=$(grep "${original[$index]}" "$path")

            if [[ $tmp =~ ${original[$index]} ]]; then
                echo "File: $path"
                echo "Matched Line: $tmp"
                echo " "
                sed -i "s/${original[$index]}/${substitutes[$index]}/g" "$path"
            fi
        done
    fi
done

```
