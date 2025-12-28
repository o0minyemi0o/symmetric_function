# Symmetric Function - SageMath Environment

이 저장소에는 SageMath가 설치되어 있습니다.

## 설치된 버전
- SageMath version 10.7 (Release Date: 2025-08-09)
- Python 3.12

## SageMath 사용 방법

### 1. 대화형 모드로 실행
```bash
/opt/miniconda3/envs/sage/bin/sage
```

### 2. Python 스크립트로 실행
```bash
/opt/miniconda3/envs/sage/bin/sage -python your_script.py
```

### 3. 명령어 직접 실행
```bash
/opt/miniconda3/envs/sage/bin/sage -c "print(factorial(10))"
```

### 4. Jupyter Notebook 실행
```bash
/opt/miniconda3/envs/sage/bin/sage -n jupyter
```

## 예제

### 기본 연산
```python
# SageMath를 대화형으로 실행 후
sage: 2 + 2
4

sage: factorial(5)
120

sage: factor(2024)
2^3 * 11 * 23
```

### 대칭 함수 (Symmetric Functions)
```python
sage: Sym = SymmetricFunctions(QQ)
sage: s = Sym.schur()
sage: h = Sym.homogeneous()
sage: s[2,1]
s[2, 1]
```

## 환경 변수 설정 (선택사항)

편의를 위해 bash 프로파일에 alias를 추가할 수 있습니다:

```bash
echo 'alias sage="/opt/miniconda3/envs/sage/bin/sage"' >> ~/.bashrc
source ~/.bashrc
```

이제 `sage` 명령어만으로 실행할 수 있습니다.

## 설치 정보

- 설치 위치: `/opt/miniconda3/envs/sage`
- Conda 환경명: `sage`
- Python 버전: 3.12

## 문제 해결

SageMath 관련 문제가 발생하면 다음을 확인하세요:

1. 환경 활성화 확인:
   ```bash
   /opt/miniconda3/bin/conda activate sage
   ```

2. 버전 확인:
   ```bash
   /opt/miniconda3/envs/sage/bin/sage --version
   ```

3. 패키지 업데이트:
   ```bash
   /opt/miniconda3/bin/conda update -n sage -c conda-forge sage
   ```
