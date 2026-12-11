# MyRumae · 강의자료 수집·정리

서울시립대학교 온라인강의실에서 강의자료를 자동으로 받아, 과목별로 본문과 출처를 찾아볼 수 있게 만든 로컬 앱입니다. 강의자료 요약을 위해 Ollama 기반 로컬 LLM도 시험했습니다. 공개 데모에서 사용할 수 있는 흐름은 자료 수집부터 문서 생성까지입니다.

1. **수집과 중복 제거** — Playwright로 로그인한 뒤 강좌별 자료와 첨부파일을 내려받습니다. 파일 내용의 SHA-256 해시를 비교해 이미 받은 자료를 다시 저장하지 않습니다. [수집](backend/app/collector/course_page.py) · [다운로드](backend/app/downloader/download.py)
2. **형식별 본문 추출** — PDF는 PyMuPDF로 읽고 필요하면 pdfplumber로 다시 시도합니다. PPTX·DOCX는 python-pptx와 python-docx로 읽습니다. 스캔 PDF용 PaddleOCR를 검토·시도했으며 공개 데모에서는 OCR이 비활성화돼 있습니다. [PDF](backend/app/parser/pdf.py) · [Office 문서](backend/app/parser/office.py) · [데모 OCR 처리](backend/app/parser/ocr.py)
3. **원문으로 돌아갈 수 있는 문서** — 추출한 본문을 자료별 DOCX로 만들고 페이지 번호와 출처를 남깁니다. [문서 생성](backend/app/docs/docx_writer.py) · [포트폴리오](https://siajin-blue-timeline.workspace-170469.chatgpt.site/#myrumae)
