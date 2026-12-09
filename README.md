<h1 align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=00FF99&center=true&vCenter=true&width=500&lines=isaaw404;Student+%40+SMK+Negeri+1+Cikalong+Kulon;Exploring+Systems%2C+C+%26+Web+Dev" alt="Typing SVG" />
</h1>

<p align="center">
  <a href="https://isaaw.web.id">
    <img src="https://img.shields.io/badge/website-isaaw.web.id-0d1117?style=flat-square&logo=googlechrome&logoColor=00FF99" />
  </a>
  <img src="https://img.shields.io/badge/os-linux-0d1117?style=flat-square&logo=linux&logoColor=00FF99" />
  <img src="https://img.shields.io/badge/editor-neovim--%2F--vscode-0d1117?style=flat-square&logo=neovim&logoColor=00FF99" />
  <img src="https://komarev.com/ghpvc/?username=isaaw404&label=views&style=flat-square&color=00FF99" />
</p>

---

### `whoami.c`

```c
#include <stdio.h>

typedef struct {
    char *handle;
    char *role;
    char *school;
    char *interests[3];
} Developer;

int main(void) {
    Developer dev = {
        .handle = "M Wildan Hidayat",
        .role   = "Student & Tech Enthusiast",
        .school = "SMK Negeri 1 Cikalong Kulon",
        .interests = {"Systems Programming (C/Linux)", "Web Infrastructure", "CLI Tooling"}
    };

    printf("[%s]\n", dev.handle);
    printf("School   : %s\n", dev.school);
    printf("Focus    : %s\n", dev.role);
    printf("Interests: %s, %s, %s\n", 
           dev.interests[0], dev.interests[1], dev.interests[2]);

    return 0;
}
