# Panasonic TU-2000x

## fonts

Fonts created by _itogi_ who was able to extract the character maps from the Panasonic decoder's ROMs:  
* https://fontstruct.com/fontstructions/show/2930861/tu-1000x-normal
* https://fontstruct.com/fontstructions/show/2931069/tu-1000x-bold

## roms

A small tangent on characters in ROMs: They are at the end of the last binary file, full character map consists of:  
* 96 characters in normal weight at 8x10 pixels per tile
* 96 characters in Bold weight at 8x12
* 111 extra characters at 8x10
* 111 extra characters at 8x12

Each tile includes metadata about characters at the top line:  
* Bit 0 - vertical offset (0 - 0, 1 - -1). Unused in Bold tiles
* Bit 1 - character's type (0 - punctuation, 1 - alphanumeric)
* Bits 2-3 - character width between 3 to 6 (00 - 3, 01 - 4, 10 - 5, 11 - 6) if bit 6 is not 1, otherwise between 1 and 2 (10 - 1, 11 - 2). If bits 2-3 and 7 are 0, character width is 7.
* Bits 4-5 are unused
* Bit 6 - character width of less than 3  (0 - > 3, 1 - < 3)
* Bit 7 - horizontal position of first bit in character's data (0 - 0, 1 - 1)

Character data starts from the second line in the tile. 
