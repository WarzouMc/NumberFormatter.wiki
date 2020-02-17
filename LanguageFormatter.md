# LanguageFormatter:
1. ## Call :
NumberFormatter.LanguageFormatter

2. ## Constructor :
public LanguageFormatter.FRENCH 
>  Call the class with French numbers mark

public LanguageFormatter.USA
>  Call the class with custom USA numbers mark

3. ## Method :
LanguageFormatter setPointChar(char pointChar) 
  > -> Set the point character of the out number (default : '.')

String convert(int integer, double afterPoint) -> convert an integer with `x` number after the point

  > -> 48166 : 48.2K

String convert(long llong, double afterPoint) -> transforme a long with `x` number after the point

  > -> 692151961 : 692.15B