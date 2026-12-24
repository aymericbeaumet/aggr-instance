---
title: 'Tell HN: Merry Christmas'
link: https://news.ycombinator.com/item?id=51039205
source: hnrss-org
published: 2026-12-24T15:58:26Z
updated: 2026-12-24T15:58:26Z
first_seen: 2026-12-24T17:38:59.493566517Z
authors:
- Bluestein
summary: 'Virtual UM66T -- melody ROM dump (reconstruction) Source: Ken Shirriff, ''Reverse-engineering a tiny 1980s chip that plays Christmas tunes'' Word = 6 bits: 4-bit pitch code + 2-bit duration (00=8th, 01=quarter, 10=half) w00: 000100 START/loop code w01: 011100 E5 eighth Jingle Bells w02: 011100 E5 eighth w03: 011101 E5 quarter w04: 011100 E5 eighth w05: 011100 E5 eighth w06: 011101 E5 quarter w07: 011100 E5 eighth w08: 100100 G5 eighth w09: 010100 C5 eighth w10: 011000 D5 eighth w11: 011110 E5 half w12: 100000 F5 eighth w13: 100000 F5 eighth w14: 100000 F5 eighth w15: 100001 F5 quarter w16: 100000 F5 eighth w17: 011100 E5 eighth w18: 011101 E5 quarter w19: 011100 E5 eighth w20: 011000 D5 eighth w21: 011001 D5 quarter w22: 011100 E5 eighth w23: 011001 D5 quarter w24: 100110 G5 half w25: 001000 G4 eighth Santa Claus Is Coming to Town w26: 001000 G4 eighth w27: 011100 E5 eighth w28: 100000 F5 eighth w29: 100101 G5 quarter w30: 001100 A4 eighth w31: 001100 A4 eighth w32: 100000 F5 eighth w33: 100100 G5 eighth w34: 101001 A5 quarter w35: 010000 B4 eighth w36: 010000 B4 eighth w37: 100100 G5 eighth w38: 101000 A5 eighth w39: 101101 B5 quarter w40: 110010 C6 half w41: 010101 C5 quarter We Wish You a Merry Christmas w42: 100000 F5 eighth w43: 100000 F5 eighth w44: 100100 G5 eighth w45: 100000 F5 eighth w46: 011100 E5 eighth w47: 011001 D5 quarter w48: 011001 D5 quarter w49: 010101 C5 quarter w50: 100000 F5 eighth w51: 100000 F5 eighth w52: 100100 G5 eighth w53: 100000 F5 eighth w54: 011100 E5 eighth w55: 011101 E5 quarter w56: 011101 E5 quarter w57: 100100 G5 eighth w58: 100100 G5 eighth w59: 101000 A5 eighth w60: 100100 G5 eighth w61: 100000 F5 eighth w62: 011110 E5 half w63: 000100 START/loop code (loop back) Scale ROM (reconstructed; N = LFSR shifts, f = 32768/N): code note start N f_out cents off 000010 G4 1001010 84 390.1 -8.4 000011 A4 0000101 74 442.8 +11.0 000100 B4 0100011 66 496.5 +9.1 000101 C5 0100100 63 520.1 -10.4 000110 D5 0110110 56 585.1 -6.5 000111 E5 1011010 50 655.4 -10.3 001000 F5 1111011 47 697.2 -3.1 001001 G5 0011011 42 780.2 -8.4 001010 A5 1011000 37 885.6 +11.0 001011 B5 0100101 33 993.0 +9.1 001100 C6 1101001 31 1057.0 +17.3 Comments URL: https://news.ycombinator.com/item?id=51039205 Points: 247 # Comments: 58'
content: extracted
html: 2026-12-24-tell-hn-merry-christmas.html
---

```
  Virtual UM66T -- melody ROM dump (reconstruction)
  Source: Ken Shirriff, 'Reverse-engineering a tiny 1980s chip that plays Christmas tunes'
  Word = 6 bits: 4-bit pitch code + 2-bit duration (00=8th, 01=quarter, 10=half)

  w00: 000100  START/loop code             
  w01: 011100  E5  eighth                  Jingle Bells
  w02: 011100  E5  eighth                  
  w03: 011101  E5  quarter                 
  w04: 011100  E5  eighth                  
  w05: 011100  E5  eighth                  
  w06: 011101  E5  quarter                 
  w07: 011100  E5  eighth                  
  w08: 100100  G5  eighth                  
  w09: 010100  C5  eighth                  
  w10: 011000  D5  eighth                  
  w11: 011110  E5  half                    
  w12: 100000  F5  eighth                  
  w13: 100000  F5  eighth                  
  w14: 100000  F5  eighth                  
  w15: 100001  F5  quarter                 
  w16: 100000  F5  eighth                  
  w17: 011100  E5  eighth                  
  w18: 011101  E5  quarter                 
  w19: 011100  E5  eighth                  
  w20: 011000  D5  eighth                  
  w21: 011001  D5  quarter                 
  w22: 011100  E5  eighth                  
  w23: 011001  D5  quarter                 
  w24: 100110  G5  half                    

  w25: 001000  G4  eighth                  Santa Claus Is Coming to Town
  w26: 001000  G4  eighth                  
  w27: 011100  E5  eighth                  
  w28: 100000  F5  eighth                  
  w29: 100101  G5  quarter                 
  w30: 001100  A4  eighth                  
  w31: 001100  A4  eighth                  
  w32: 100000  F5  eighth                  
  w33: 100100  G5  eighth                  
  w34: 101001  A5  quarter                 
  w35: 010000  B4  eighth                  
  w36: 010000  B4  eighth                  
  w37: 100100  G5  eighth                  
  w38: 101000  A5  eighth                  
  w39: 101101  B5  quarter                 
  w40: 110010  C6  half                    

  w41: 010101  C5  quarter                 We Wish You a Merry Christmas
  w42: 100000  F5  eighth                  
  w43: 100000  F5  eighth                  
  w44: 100100  G5  eighth                  
  w45: 100000  F5  eighth                  
  w46: 011100  E5  eighth                  
  w47: 011001  D5  quarter                 
  w48: 011001  D5  quarter                 
  w49: 010101  C5  quarter                 
  w50: 100000  F5  eighth                  
  w51: 100000  F5  eighth                  
  w52: 100100  G5  eighth                  
  w53: 100000  F5  eighth                  
  w54: 011100  E5  eighth                  
  w55: 011101  E5  quarter                 
  w56: 011101  E5  quarter                 
  w57: 100100  G5  eighth                  
  w58: 100100  G5  eighth                  
  w59: 101000  A5  eighth                  
  w60: 100100  G5  eighth                  
  w61: 100000  F5  eighth                  
  w62: 011110  E5  half                    
  w63: 000100  START/loop code             (loop back)

  Scale ROM (reconstructed; N = LFSR shifts, f = 32768/N):
    code  note     start    N    f_out  cents off
  000010    G4 1001010   84   390.1      -8.4
  000011    A4 0000101   74   442.8     +11.0
  000100    B4 0100011   66   496.5      +9.1
  000101    C5 0100100   63   520.1     -10.4
  000110    D5 0110110   56   585.1      -6.5
  000111    E5 1011010   50   655.4     -10.3
  001000    F5 1111011   47   697.2      -3.1
  001001    G5 0011011   42   780.2      -8.4
  001010    A5 1011000   37   885.6     +11.0
  001011    B5 0100101   33   993.0      +9.1
  001100    C6 1101001   31  1057.0     +17.3
```
