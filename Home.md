# Welcome to the lzwDecompression wiki! 

This was a project that I completed for an interview for a company. LZW is a universal lossless data compression algorithm created by Abraham Lempel, Jacob Ziv, and Terry Welch in 1984.

LZW is used to compress byte codes by building up a dictionary of phrases or sequences of bytes(typically characters). The really cool thing about the algorithm is that it doesn't require any configuration information to be sent across for decompression. The algorithm is used to compress, GIF, TIFF, V.42bis, PDF, PS, ZIP files.

### Compression Pseudocode
```
 1:  begin
 2:     create_empty_dictionary(D)
 3:     for each (a in ABECEDA) do
 4:      begin 
 5:        add_to_dictionary(a,D) 
 6:      end 
 7:     S := ""  
 8:     while (!EOF) do 
 9:      begin  
10:        readSymbol(z)
11:        if (find_in_dictionary(Sz,D)) then
12:           S := Sz
13:        else 
14:         begin
15:           output(pointer(S,D))
16:           add_to_dictionary(Sz,D)
17:           S := z
18:         end
19:      end
20:  end
```
### Decompression Pseudocode
```
 1:  begin
 2:     tmp = ""
 3:     initialization of the dictionary
 4:     while ((code = read code) != EOF) do
 5:      begin
 6:        if ( is phrase with code (code) in dictionary ) then
 7:         begin
 8:           phrase := dictionary[code]
 9:           output(phrase)
10:           add to dictionary (tmp + first character of phrase)
11:         end
12:        else 
13:         begin
14:           if ( code > maximum index of dictionary + 1 ) then
15:              exit
16:           phrase := tmp + first char of tmp
17:           output(phrase)
18:           add to dictionary (phrase)
19:         end
20:        tmp := phrase
21:      end
22:  end
```