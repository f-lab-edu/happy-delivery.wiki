 ./gradlew checkStyleMain > main 점검<br>
 ./gradlew checkStyleMain > test 점검


1. ‘CLASS_DEF’ should be separated from previous line.
    - 앞 문장과 한칸 띄워라

2. Missing a Javadoc comment. <br>
		/** <br> 
 		* makeTotalAddress. <br>
		 */ <br>
		class와 함수에 주석 필요 /**…와 문장끝에 .이 붙어야함

3. Wrong lexicographical order for 
    - 알파뱃 순으로 정렬하라

4. Line is longer than 100 characters (found 103).
    - 줄수가 너무 길다 띄워쓰기

5. Extra separation in import group before
    - 띄어쓰기 하지마라

6. Using the ‘.*’ form of import should be avoided 
    - 명확하게 import를 작성해라 * 쓰지마라

7. JLS에서 권장하는 modifier 순서에 맞지 않는다.
    - 정확하게 사용해야하는 modifier 확인하고 순서에 맞게 작성 한다.

