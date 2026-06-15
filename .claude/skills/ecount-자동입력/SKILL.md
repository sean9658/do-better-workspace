---
name: ecount-자동입력
description: 이카운트 ERP 자동입력 — 발주서를 판매입력으로 변환·등록, 구매입력, 거래처등록. "판매 올려줘", "판매입력", "구매입력", "거래처 등록", "발주 변환", "이카운트 올려줘", "발주서 올려줘" 등을 언급하면 실행.
---

# 이카운트 자동입력 스킬

프로젝트: `10-projects/ecount-api-자동입력/` (코드 `ecount_auto/`, 마스터 `master/`).
전체 상황은 `STATUS.md`, 명세/규칙은 `01`~`05`-*.md 참조.

## 공통 원칙 (항상 지킬 것)
- 설정은 `.env`(회사코드/USER_ID/API_CERT_KEY/ECOUNT_ENV=test|live). **인증키는 절대 채팅에 출력 금지.**
- **실행 전 항상 변환 결과(미리보기)를 먼저 보여주고, 사용자 확인 후 실제 등록.**
- `ECOUNT_ENV=live`(운영)는 실거래 반영 → 등록 직전 건수·내용 재확인. 처음 검증은 `test`(테스트존)에서.
- 인증 실패는 즉시 중단(동일 IP 10회 실패 시 ERP까지 차단). 반복 재시도 금지.
- 작업 디렉터리: `cd 10-projects/ecount-api-자동입력`, `export PYTHONIOENCODING=utf-8`.

## 1) 판매입력 — 발주서 → 판매
1. 발주서 파일 경로 + 채널 확인(롯데마트·롯데슈퍼·이랜드·GS25 …). NAS 원본은 windows-mcp로 로컬 복사 후 사용.
2. 변환 미리보기:
   `python -m ecount_auto.order_convert <채널> <발주서.xlsx>`
3. 결과·미매칭 확인 → 사용자 확인 후 등록:
   ```python
   from ecount_auto import load_settings, EcountClient
   from ecount_auto.catalog import Catalog
   from ecount_auto.order_convert import convert
   cat=Catalog(); bulk,unmatched=convert(path, channel, cat)
   EcountClient(load_settings()).save_sale(bulk)   # 성공/실패/전표번호 보고
   ```
4. 미매칭(신규점포 등)은 거래처등록(3번)으로 안내.

## 1-b) 발주서 통합 (여러 채널 한 번에)
- `python integrate_orders.py` → `out/발주통합_<날짜>.xlsx` (시트: 통합/미매칭/요약).
- 채널별 변환설정(구분코드·헤더행·거래처키·단위·컬럼)은 **`08-채널변환설정.md`** + 코드 `order_convert.CHANNELS` 에 정본 보관. 신규 채널 = CHANNELS + integrate_orders.FILES 각 1줄.
- 현재 가동: 롯데마트·롯데슈퍼·이랜드·GS25·E24·GS슈퍼. 보류: 와인앤모어(WM 전산코드 없음)·K7(내부코드)·이마트(피벗)·농협(수작업).
- ※ 프로젝트가 `10-projects/코워크 전용/ecount-api-자동입력/`로 이동됨(경로 주의).

## 2) 구매입력
- 매입 데이터 → `mapping.build_purchase_bulk(rows, vat_rate)` 또는 구매 채널 convert → `EcountClient.save_purchase(bulk)`.
- 매출입력양식과 동일 구조, 구조키 `PurchasesList`.

## 3) 거래처등록 (신규 점포)
**필드 규칙 (처음 생성 시 함께 입력):**
- **거래처코드(BUSINESS_NO)** = 채널prefix + 점포코드 (예: `LS3543`, `ED4756`, `NBR3252`). 농협은 매핑json의 거래처코드(NS01 등).
- **거래처명(CUST_NAME)** = 점포명 (에브리데이/노브랜드는 발주 점포명 그대로 `EDFC..`/`NBR..`; 롯데슈퍼는 "롯데슈퍼␣점포명").
- **거래처그룹1(CUST_GROUP1)** = **채널코드** ← ✅실측 확정(2026-06-02). 사전에 거래처그룹1 코드가 ERP에 등록돼 있어야 함(등록완료).
  맵: 롯데슈퍼=LS·롯데마트=LM·에브리데이=ED·이마트=EM·노브랜드=NBR·트레이더스=TR·GS25=GS·GS슈퍼=GSS·이랜드=EL·세븐일레븐=K7·이마트24=E24·**농협=NH**·와인앤모어=WM

```python
EcountClient(load_settings()).save_basic_cust([
  {"BUSINESS_NO":"ED4756", "CUST_NAME":"EDFC천안청당점", "CUST_GROUP1":"ED"},
  {"BUSINESS_NO":"NBR3252", "CUST_NAME":"NBR양주옥정2점", "CUST_GROUP1":"NBR"},
])
```

**주의 (실측):**
- ⚠️ **SaveBasicCust는 신규생성 전용** — 같은 거래처코드 재전송 시 "중복 코드" 거부(수정 불가). → 처음 생성에 CUST_GROUP1까지 한 번에. 기존 건 수정은 화면에서.
- **거래처구분(매출그룹 A001 하위)·전산코드(문자형6)는 API로 안 들어감** — 거래처구분은 맞는 API필드 없음, 문자형6은 거래처등록 기본탭에 없어 무시됨. → **거래처그룹1(CUST_GROUP1)로 채널분류**를 대체. (CONT6/CUST_GROUP2 보내도 안 저장됨)
- **거래처 매칭은 전산코드 없이도 OK**: 거래처코드=채널prefix+점포코드 구성매칭(catalog) + 보조파일. → 전산코드 미입력이어도 통합 미매칭 0.
- ⚠️ **운영(live)**: 거래처등록 API는 운영에서 검증완료. 단 신규 거래처그룹1 코드도 운영에 등록돼 있어야 CUST_GROUP1 저장됨.
- 등록 후 거래처목록(ESA001M) 재export → `master/거래처마스터.xlsx` 갱신.

## 매칭 규칙 (요약)
- **품목**: 바코드 → ERP품목코드(`master/Product_Mapping.xlsx`). 같은 바코드=동일 단가(입수만 차이).
- **거래처**: ERP거래처 `구분코드`+`전산코드` = 채널 + 점포/센터코드. 점포형(ED·EM·LM·LS·EL·NB·TR)=점포코드, 센터형(GS·K7)=센터코드, E24=센터명.
- **출하창고**: 품목 상/저온값 → `1438→3100, 1312→3000, 9999→9999`.
- **수량**: 낱개(EA) = 발주수량 × 입수.
- **단가**: 발주서에 있으면 사용, 없으면 공급가표(Product_Mapping '공급가' 시트, 바코드 기준).

## 채널 추가 시
`ecount_auto/order_convert.py`의 `CHANNELS`에 헤더행·컬럼·구분코드·키타입 추가. 컬럼 위치는 `04-거래처별-발주서-분석.md` 참조.
