```
#pragma warning(disable:4996)
#include <stdio.h>
int main()
{
	FILE* fp = NULL;

	fp = fopen("mydata.txt", "wt");

	fprintf(fp, "%d %g %s\n", 100, 3.14, "Hello"); //출력 코드 사이 공백은 필수, 파일 포맷이 필요
	fclose(fp);

	FILE* fpRead = NULL;
	fpRead = fopen("mydata.txt", "rt");
	int n;
	double d;
	char buf[1024];
	fscanf(fpRead, "%d %lf %s", &n, &d, buf);
	fclose(fpRead);

	printf("data : %d %g %s\n", n, d, buf);
}
```
```
/*#pragma warning(disable:4996)
#include <stdio.h>
int main()
{
	FILE* fp = NULL;

	fp = fopen("mydata.txt", "wt");

	printf(f, "data hello~ : %d\n", 101); //모니터에 출력
	fprintf(stdout, "data hello~ : %d\n", 102); //모니터로 출력
	fprintf(fp, "data hello~ : %d\n", 103);

	fclose(fp);
}*/
```
```c
/*#pragma warning(disable:4996)
#include <stdio.h>
int main()
{
	FILE* fp = NULL; 

	fp = fopen("mydata.txt", "wt"); 

	fprintf(fp, "data hello~ : %d\n", 101);
	fprintf(fp, "data hello~ : %d\n", 102);
	fprintf(fp, "data hello~ : %d\n", 103);

	fclose(fp); 
}*/
```
```
/*#pragma warning(disable:4996)
#include <stdio.h>
int main()
{
	FILE* fp = NULL; //(애스트리크)*는 파일의 주소를 변환하는 역할(?)
	//FILE : 파일 구조체(정보를 저장하는 역할/ 신경 안 써도 됨)

	fp = fopen("mydata.txt", "wt"); //1. 파일 열기
	//"wt" = write and text 의 의미를 지님.

	fprintf(fp, "data hello~ : %d\n", 102); //2. 파일 R/W

	fclose(fp); //파일 닫기

}*/
```