#About Files
  
  
### header files
  
##### basicInfo.h

Square구조체, Pos구조체 등 프로젝트에 기본으로 필요한 구조체와 SIZE등의 define문으로 구성되어있다.  

##### moveCells.h

rightShiftCell, mergeCells 등 블록을 이동시킬 때 필요한 함수들의 원형이 선언되어있다.  

##### drawBoard.h

Board를 그리는 draw함수 뿐만 아니라 draw함수에서 필수적으로 필요한 getEmptyCells, cleanCells 등의 함수들의 원형이 선언되어있다.  

##### commonFunc.h

그 외의 일반적인 함수들이 선언되어있다.    

### source files
  

##### moveCells.c

rightShiftCell, mergeCells 등 블록을 이동시킬 때 필요한 함수들로 구성되어있다.  

##### drawBoard.c

Board를 그리는 draw함수 뿐만 아니라 draw함수에서 필수적으로 필요한 getEmptyCells, cleanCells 등의 함수들의 코드로 구성되어있다.


##### commonFunc.c

그 외의 일반적인 함수들이 선언되어있다.  

##### game.c

main함수가 위치해있다.  