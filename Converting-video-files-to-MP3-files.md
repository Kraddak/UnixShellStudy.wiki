As a Japanese learner/enthusiast I have hoarded various japanese videos/anime and wanted to listen to them for personal learning purposes. I usually listen to them while cooking, walking, cleaning, etc... Therefore tha video part of the file has no use for me, and I wanted to save memory on my phone. I wanted therfore to convert entire season of series/anime into MP3 files. This simple [program](https://github.com/Kraddak/UnixShellStudy/blob/61747acf92c66f32af3a07ed4130b0f5be781524/videoToAudio.sh#L1) helped me save a ton of time.
So we have a directory full of videos "src", and an empty directory "dest"
```bash
src=/tmp/original
dest=/tmp/done
```

If needed we can rearrange the title of the files, or just leave this empty, and have our episodes named by numbers 1, 2, 3...
```bash
title=
let count=0
```

I always assumed that my directory had only the files I wanted, and therefore I didn't made any particular checks. In any case, we need to have the path/names of all the video files, `$(ls "$src")` generate an array of path/name of all the files are in the directory $src.
```bash
for x in $(ls "$src")
do
    let count=$count+1
    s="$src/$x"
    echo Path source: $s

    duration=$(ffmpeg -i "$s" 2>&1 | grep Duration | cut -c 13-23)
    echo Video length: $duration    
```
Let's break out this line `duration=$(ffmpeg -i "$s" 2>&1 | grep Duration | cut -c 13-23)`
1. ffmpeg -i "$s" 2>&1 : `ffmpeg -i "$s"` will give us some informations about the video in $s. The redirection of sterr to stout is for mantaining the output (2>&1) format constant. So this is basically a string with informations about the video.
2. grep Duration : we search the line containing the "Duration" string.
3. cut -c 13-23 : we cut the string from the 13 position to the 23.
4. The variabal duration will contains something like "00:00:00.00". 

```bash
    minSec=${duration/??:/}
    minSec=${minSec/\.??/}
    min=${minSec/:??/}
    sec=${minSec/??:/}
    echo Duration expressed as minutes and seconds : $minSec $min $sec
```
here I am extracting the minutes and seconds and putting them in their related variables. I nevere needed to deal to an hour long over videos so far.
If the video was an anime episode, I might want to cut the ending.
```bash
    let ending=0
    #subtract the ending duration from the whole video duration
    let targetLength=$min*60+$sec-$ending
    let min=$targetLength/60
    let sec=$targetLength-$min*60
    formatLength=00:$min:$sec
    echo Target length: $formatLength
```
We can finally give the command of conversion to ffmpeg.
```bash
    y | ffmpeg -i "$s" $dest/${title}${count}
done
```