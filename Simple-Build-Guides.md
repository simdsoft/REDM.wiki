## Cmake
```sh
# 使用cmake生成vs的.sln
# vs2019 x86, 去掉-A Win32则为x64
cmake -A Win32 -Bbuild -DUSE_ALLMT_=OFF -DUSE_DMSKIA_=OFF -DUSE_DMDLL_=ON -DUSE_EXTERN_PUGIXML=OFF
# build解决方案所有工程
cmake --build build --config Debug
```