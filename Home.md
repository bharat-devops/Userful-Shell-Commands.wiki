Welcome to the Userful-Shell-Commands wiki!

To sort the open file descriptors with process and its count:
lsof |awk '{count[$1]++} END {for (word in count) print word, count[word]}' |sort