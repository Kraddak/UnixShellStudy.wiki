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


```bash
for x in $(ls "$src")
do
    let count=$count+1
    s="$src/$x"
    echo Path source: $s

    duration=$(ffmpeg -i "$s" 2>&1 | grep Duration | cut -c 13-23)
    echo Video length: $duration    

    minSec=${duration/??:/}
    minSec=${minSec/\.??/}
    min=${minSec/:??/}
    sec=${minSec/??:/}
    echo Duration expressed as minutes and seconds : $minSec $min $sec

    let ending=0
    #subtract the ending duration from the whole video duration
    let targetLength=$min*60+$sec-$ending
    let min=$targetLength/60
    let sec=$targetLength-$min*60
    formatLength=00:$min:$sec
    echo Target length: $formatLength

    y | ffmpeg -i "$s" $dest/${title}${count}
    # y | ffmpeg -i "$s" -to $formatLength $dest/$title_$count.mp3

done
```