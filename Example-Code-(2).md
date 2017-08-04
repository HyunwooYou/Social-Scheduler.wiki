## Extract meaningful feature

1. (http://shineware.tistory.com/entry/KOMORAN-ver-24) 사이트에서 라이브러리 및 데이터 파일 다운로드 
1. 프로젝트 설정에서 'KOMORAN ver2.4' 라이브러리 추가 
1. Model 파일 경로 확인 후 코드 상에서 경로 설정
1. analyze 메소드에 파라미터로 String 입력 
1. 품사별로 분리된 결과 확인 

1. ### Sample code
* analyze(String sentence) : Sentence 분석 결과를 반환합니다. 
* Komoran : 형태소를 분석합니다. 

        Komoran komoran = new Komoran("D:\\4_Shineware\\05_KOMORAN_2.0\\models");

        List<List<Pair<String,String>>> result = komoran.analyze("안녕하세요? 좋은 아침입니다.");
        for (List<Pair<String, String>> eojeolResult : result) {
            for (Pair<String, String> wordMorph : eojeolResult) {
            System.out.println(wordMorph);
          }
          System.out.println();
        }


***

2. ### Result 
- 명사는 사용자의 관심사를 추출하는데 사용됩니다. <br>
- first, second 중에서 second는 형태소를 의미합니다. 명사는 NNG로 표현됩니다. <br>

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