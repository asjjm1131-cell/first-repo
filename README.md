# first-repo
안녕하세요### 과제 5 - Merge Conflict

1. 충돌이 왜 발생했는지  
fast-mode 브랜치와 safe-mode 브랜치에서 config.txt의 speed 값을 서로 다르게 수정했고,
main에서 fast-mode를 먼저 병합한 뒤 safe-mode를 병합하는 과정에서
같은 줄을 다르게 수정한 이력이 충돌을 발생시켰다.

2. 어떻게 해결했는지  
config.txt 파일의 충돌 표시(<<<<<<<, =======, >>>>>>>)를 삭제하고
speed 값을 150으로 직접 수정한 후 git add와 git commit으로 충돌을 해결하였다.

3. git status가 뭐라고 나왔는지  
You have unmerged paths.  
both modified: config.txt

