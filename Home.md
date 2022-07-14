## 제목
여기는 본문

* 리스트 1
* 리스트 2

> 여기는 인용문입니다.

'''
public class Main {
	public static void main(String[] args) throws IOException {

		BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));

		boolean[] check = new boolean[100];

		int number = 1;
		String strNum;

		while (number < 100) {
			
			bw.write(Integer.toString(number));
			bw.newLine();
			
			strNum = String.valueOf(number);
			for (int i = 0; i < strNum.length(); i++) {
				number += Character.getNumericValue(strNum.charAt(i));
				
			}
			
		}

		bw.flush();
		bw.close();
	}
}
'''