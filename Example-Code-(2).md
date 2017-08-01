# Extract meaningful feature

1. Download library and data file http://shineware.tistory.com/entry/KOMORAN-ver-24 
1. Add “KOMORAN ver2.4” library to project and set . 
1. Check the path of the models and set them in your code. 
1. Write sample sentence in analyze method. 
1. Check the results in the screen.

### Sample code
* analyze(String sentence) : Returns the analysis of the entered sentence. 
* Komoran : Perform morpheme analysis

        Komoran komoran = new Komoran("D:\\4_Shineware\\05_KOMORAN_2.0\\models");

        List<List<Pair<String,String>>> result = komoran.analyze("안녕하세요? 좋은 아침입니다.");
        for (List<Pair<String, String>> eojeolResult : result) {
            for (Pair<String, String> wordMorph : eojeolResult) {
            System.out.println(wordMorph);
          }
          System.out.println();
        }


***

### Result 
- Nouns are used to extract user interests. <br>
- The value of second means morpheme. In general, NNG representing nouns are used.<br>

        Pair [first=안녕, second=NNG]
        Pair [first=하, second=XSV]
        Pair [first=시, second=EP]
        Pair [first=어요, second=EF]
        Pair [first=?, second=SF]

        Pair [first=좋, second=VA]
        Pair [first=은, second=ETM] 
        Pair [first=아침, second=NNG]
        Pair [first=이, second=VCP]
        Pair [first=ㅂ니다, second=EF]
        Pair [first=., second=SF]1. 