# Build LLVM library

## Windows
1. Clone source code of LLVM    
  ```
  git clone https://github.com/llvm-mirror/llvm.git D:\llvm.git
  git checkout release_70
  cd D:\llvm.git\tools
  git clone https://github.com/llvm-mirror/clang.git clang
  ```

2. Build for **Release** version
  ```
  cd ~/llvm.git
  mkdir build-release
  cd build-release
  cmake -G "Unix Makefiles" .. -DCMAKE_BUILD_TYPE=Release
  ```

3. Build for **Debug** version
  ```
  cd ~/llvm.git
  mkdir build-debug
  cd build-debug
  cmake -G "Unix Makefiles" .. -DCMAKE_BUILD_TYPE=Debug
  ```


## Linux/macOS
1. Clone source code of LLVM    
  ```
  git clone https://github.com/llvm-mirror/llvm.git ~/llvm.git
  git checkout release_70
  cd llvm.git/tools
  git clone https://github.com/llvm-mirror/clang.git clang
  ```

2. Build for **Release** version
  ```
  cd ~/llvm.git
  mkdir build-release
  cd build-release
  cmake -G "Unix Makefiles" .. -DCMAKE_BUILD_TYPE=Release -DLLVM_ABI_BREAKING_CHECKS=FORCE_ON
  ```

3. Build for **Debug** version
  ```
  cd ~/llvm.git
  mkdir build-debug
  cd build-debug
  cmake -G "Unix Makefiles" .. -DCMAKE_BUILD_TYPE=Debug
  ```
