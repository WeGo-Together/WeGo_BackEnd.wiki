## 1️⃣ Group APIs
- [V1: Group API](V1-Group-API)
- [V2: Group API](V2-Group-API)

## 2️⃣ V2 모임 서비스 킥오프 


## 3️⃣ V2 모임 서비스 요구사항 확인
### 1. 🖼️ 이미지 정책(사전 업로드 방식)
**핵심 내용 정리**
- 모임 이미지는 “사전 업로드 → imageKey로 등록” 방식입니다.
- 업로드는 최대 3장, 변형은 440x240 / 100x100 WEBP 2종입니다.
- pre-upload imageKey는 2시간 유효하며, 업로더만 사용할 수 있고, 사용 시 1회 소비됩니다.
- 수정의 imageKeys는 “최종 상태”이며, `null`=변경 없음, `[]`=전체 삭제, `[..]`=그대로 최종 반영(0번째 대표)입니다.
- 모임 삭제는 DB 삭제 확정 후(커밋 후) 이미지 파일을 삭제합니다.

<details>
<summary><h4>1. 모임 이미지는 “선 업로드 → 키(imageKey)로 등록” 방식입니다.</h4></summary>

모임을 생성하거나 수정할 때 이미지를 바로 저장하지 않고, 먼저 이미지를 업로드해서 서버가 imageKey와 URL 세트를 발급합니다. <br/>
그 다음 모임 생성/수정 API에서는 imageKey 목록을 전달해서 해당 이미지를 모임에 연결합니다.

  1. 사용자는 이미지 업로드 요청을 먼저 수행한다.
  2. 서버는 업로드된 이미지마다 imageKey(고유 키) 를 발급한다.
  3. 모임 생성/수정에서는 업로드 결과로 받은 imageKey를 사용해 이미지를 확정 등록한다.

해당 정책의 목적은 “이미지 파일 업로드”와 “모임 데이터 저장”을 분리해서, 모임 생성/수정 시 데이터 정합성을 유지하고, 이미지 URL 규격을 서버가 보증하도록 하기 위함이에요.

</details>

<details>
<summary><h4>2. 사전 업로드 API는 최대 3장까지 업로드할 수 있습니다.<h4></summary>
사전 업로드 API(/api/v2/groups/images/upload)는 한 번 요청에 최대 3개 파일만 받습니다.

- 0장: 허용(이미지 없이 업로드 요청을 보내면 실질적으로 결과는 빈 배열이에요.)
- 1~3장: 정상 처리
- 4장 이상: 오류

</details>

<details>
<summary><h4>3. 업로드된 이미지는 서버가 2가지 규격으로 자동 생성합니다.<h4></summary>
사용자가 올린 이미지 1장은 서버에서 다음 2개 변형(Variant)으로 만들어 저장합니다.
올린 이미지 형식은 모두 .webp로 변환되고, 원본 이미지에 대한 정보를 보관하지 않습니다.

- 카드용 이미지: 440 x 240 (WEBP)
- 썸네일 이미지: 100 x 100 (WEBP)

<br/>

따라서 “모임 이미지 1장”은 내부적으로는 아래 2개의 URL을 갖고 있습니다. <br/>
- url440x240
- url100x100
이 URL은 클라이언트가 임의로 만들거나 조합하는 값이 아니라, 서버가 업로드 처리 과정에서 생성하고 보증하는 결과물입니다. <br/>

</details>


<details>
<summary><h4>4. 사전 업로드 결과는 2시간 동안만 유효합니다.<h4></summary>
사전 업로드로 발급된 imageKey는 2시간(TTL) 동안만 유효합니다. <br/>
2시간이 지나면 해당 imageKey로 모임 생성/수정에 사용할 수 없습니다(서버에서 찾을 수 없게 돼요.)

- 유효기간 내에 모임 생성/수정 요청에서 사용해야 합니다.
- 유효기간이 지나면 다시 업로드를 해야 합니다.

</details>

<details>
<summary><h4>5. 업로드한 사람만 그 imageKey를 확정 등록(사용)할 수 있습니다.<h4></summary>
사전 업로드로 발급된 imageKey는 업로더(uploaderId) 가 함께 저장됩니다. <br/>
만약 모임 생성/수정에서 imageKey를 사용하려고 할 때, 요청한 사용자와 업로더가 다르면 오류 처리됩니다. <br/>
따라서 다른 사람이 올린 imageKey를 가져다가 내 모임에 붙일 수 없습니다.

</details>

<details>
<summary><h4>6. imageKey는 “한 번만” 모임 생성/수정에 소비(consumed)됩니다.<h4></summary>
모임 생성/수정에서 imageKey를 사용할 때 서버는 Redis에서 그 값을 consume(가져오고 삭제해서 consume이에요!) 합니다.

1. 같은 imageKey를 두 번 재사용할 수 없습니다.
2. 모임 생성 요청에서 한 번 사용되면, 같은 imageKey로 또 다른 모임에 붙일 수 없습니다.
3. 수정에서도 마찬가지로, “새로 추가되는 이미지”는 반드시 “아직 소비되지 않은 pre-upload imageKey”여야 합니다.

</details>

<details>
<summary><h4>7. 모임 생성 시 이미지 정책<h4></summary>
📥모임 생성 요청(POST /api/v2/groups/create)에서 images가 있을 경우 <br/>

- 각 이미지 항목은 imageKey가 반드시 필요합니다.
- sortOrder는 선택으로 프론트가 보내면 그 값을 사용합니다. 만약, 안 보내면 **서버가 요청 순서대로 0(대표이미지)부터 부여**합니다.
- 또한 생성 시 이미지도 최대 3장까지 등록 가능합니다.

</details>

<details>
<summary><h4>8. 모임 수정 시 이미지 정책(핵심)</summary>
모임 수정에서 이미지 필드는 imageKeys: List<String> 형태로 받습니다. 해당 리스트는 “부분 수정용”이 아니라 최종 상태(final state)를 의미합니다. <br/>
수정 요청의 imageKeys가 의미하는 바는 다음과 같습니다.

- 이 리스트에 포함된 imageKey들만 모임에 포함됩니다.
- 리스트에 없는 기존 이미지는 삭제됩니다.
- 리스트에 있고 기존에 없던 imageKey는 신규 이미지로 추가됩니다.(사전 업로드가 필요합니다.)
- 리스트의 순서가 최종 표시 순서가 됩니다.(0번이 대표 이미지)

**8-1) 수정 요청에서 imageKeys가 null이면?**
  - 이미지 변경 없음: 기존 이미지 상태를 유지합니다.

**8-2) 수정 요청에서 imageKeys가 빈 리스트([])이면?**
- 이미지 전체 삭제: 모임에 연결된 이미지가 모두 제거됩니다.

**8-3) 수정 요청에서 imageKeys가 1~3개이면?**
- **해당 키 목록이 곧 “최종 이미지 목록 + 최종 순서”가 됩니다.(0번째가 대표 이미지에요.)**

**8-4) 수정에서 중복 imageKey는 금지**
- imageKeys 안에 동일한 key가 중복되면 오류 처리합니다.

**8-5) 수정에서 최대 3장 제한**
- imageKeys는 최대 3개까지만 허용됩니다.

</details>

<details>
<summary><h4>9. 정렬(sortOrder) 정책: “0번이 대표”</summary>
모임 이미지의 대표(썸네일/대표 노출)는 항상 sortOrder = 0 을 의미합니다.

- 이미지가 3장이면 sortOrder는 0,1,2로 관리됩니다.
- 수정에서 넘어온 imageKeys의 리스트 순서대로 0.. 재부여 됩니다.

</details>

<details>
<summary><h4>10. 모임 삭제 시 이미지 파일도 같이 삭제됩니다.(커밋 이후)</summary>
모임을 “하드 삭제”하면 DB 데이터 삭제 후, 트랜잭션 커밋이 끝난 다음 S3 파일(URL 기반) 을 삭제합니다.

1. DB가 먼저 삭제 확정
2. 그 다음 이미지 파일 삭제 수행
3. 만약 파일 삭제가 실패하더라도 DB는 이미 삭제된 상태일 수 있습니다. → (추후 재시도(outbox) 확장 포인트 고려 중)
</details>

## 2. 👥 모임 상태 · 참가 · 정원 · 역할 정책
**핵심 내용 정리**
- 모임은 RECRUITING / FULL / CLOSED / CANCELLED / FINISHED 5가지 상태를 가집니다.
- 참가 가능 여부는 모집중(RECRUITING) + 남은 자리 있음 조건으로 판단합니다.
- HOST는 참가·탈퇴가 불가능하며, 수정·삭제 권한을 가집니다.
- 참가자 수는 ATTEND 상태만 집계합니다.
- FULL 상태는 자동 전환/복귀되며, CANCELLED·FINISHED는 최종 상태입니다.

<details> 
<summary><h4>1. 모임 상태(Group Status)의 종류와 의미</h4></summary>

| 모임 상태  | 설명                                                         |
| ---------- | ------------------------------------------------------------ |
| RECRUITING | 모집 중 상태이며, 기본 상태입니다. 참가가 가능합니다.        |
| FULL       | 최대 인원에 도달한 상태입니다.<br/> 참가자는 더 받을 수 없지만, 탈퇴가 발생하면 다시 RECRUITING으로 돌아갈 수 있습니다. |
| CLOSED     | 모집이 종료된 상태입니다.<br/> 참가 및 재참가는 모두 불가능합니다 |
| CANCELLED  | 모임이 취소된 상태입니다.<br/> 더 이상 수정·참가·재개가 불가능합니다. |
| FINISHED   | 모임이 종료된 상태입니다.<br/> 더 이상 수정·참가가 불가능합니다. |

모임 생성 직후 상태는 항상 **RECRUITING** 입니다.

</details>
<details> 
<summary><h4>2. 모임 상태 전이(변경) 규칙</h4></summary>

모임 상태는 정해진 방향으로만 변경할 수 있습니다.

| 모임 상태  | 변경 가능한 상태                        |
| ---------- | --------------------------------------- |
| RECRUITING | FULL, CLOSED,  CANCELLED, FINISHED      |
| FULL       | RECRUITING, CLOSED, CANCELLED, FINISHED |
| CLOSED     | CANCELLED, FINISHED                     |
| CANCELLED  | 모임 상태 변경 불가                     |
| FINISHED   | 모임 상태 변경 불가                     |


위 규칙을 벗어난 상태 변경 요청은 모두 오류 처리됩니다.

</details>
<details> 
<summary><h4>3. 참가 가능 여부 판단 기준</h4></summary>

모임에 참가 버튼이 활성화되는 조건은 다음 두 가지를 모두 만족해야 합니다.

1. 모임 상태가 RECRUITING
2. 현재 참가 인원 < 최대 인원

아래 모임 상태에서는 참가가 불가능합니다.
- FULL
- CLOSED
- CANCELLED
- FINISHED

반드시 “모집중 + 남은 자리 있음” 상태에서만 참가가 가능합니다.

</details>
<details> 
<summary><h4>4. 모임 참가자 역할(Role) 정책</h4></summary>

모임 참가자는 다음 역할 중 하나를 가집니다.

| 모임 참가자 역할 | 설명                                                         |
| ---------------- | ------------------------------------------------------------ |
| HOST             | 모임 생성자<br />모임 수정 및 삭제 권한 보유<br />참가(ATTEND) 및 탈퇴(LEFT) 불가 |
| MEMBER           | 일반 참가자                                                  |
| MANAGER          | (현재는 확장 예정 역할)                                      |

HOST는 모임 생성 시 자동으로 부여됩니다.

</details>
<details> 
<summary><h4>5. 모임 참가자 상태(User Status)</h4></summary>

모임 참가자는 아래 상태 중 하나를 가집니다.

- ATTEND: 현재 참가 중
- LEFT: 자발적 탈퇴
- KICKED: 강제 퇴장
- BANNED: 영구 차단

참가자 수 집계에는 ATTEND 상태만 포함됩니다.

</details>
<details>
<summary><h4>6. 모임 참가(attend) 정책</h4></summary>

**📌 참가 기본 조건**
1. 로그인 사용자만 가능
2. HOST는 참가 불가
3. 모임 상태는 반드시 RECRUITING이어야 합니다.

**📌 기존 참가 이력에 따른 처리**
1. ATTEND → 오류 (이미 참가 중)
2. LEFT / KICKED → 재참가 허용
3. BANNED → 참가 불가 (오류)
4. 기존 이력 없음 → 신규 참가자로 생성

**📌재참여하는 경우**
- 상태는 ATTEND로 변경(joinedAt은 새로 기록됩니다.)

</details>
<details>
<summary><h4>7. 정원(maxParticipants) 정책</h4></summary>

참가 또는 재참가 처리 후, ATTEND 상태 참가자 수를 기준으로 정원을 체크합니다. <br/>
참가자 수가 최대 인원을 초과하면 전체 요청은 오류 처리되며 롤백됩니다.

**📌 자동 상태 변경**
- 참가자 수 == 최대 인원 → FULL로 자동 전환
- FULL 상태에서 탈퇴 발생 → RECRUITING으로 자동 복귀

</details>
<details>
<summary><h4>8. 모임 탈퇴(left) 정책</h4></summary>

HOST는 탈퇴할 수 없습니다. <br>
ATTEND 상태일 때만 탈퇴가 가능합니다.

**탈퇴 처리 결과**
- 상태는 LEFT로 변경(leftAt(탈퇴 시각)이 기록됩니다.)

</details>
<details> 
<summary><h4>9. 참가자 수 계산 기준</h4></summary>

참가자 수(participantCount)는 항상 ATTEND 상태만 기준으로 계산합니다. <br/>
LEFT, KICKED, BANNED 상태는 참가자 수에 포함되지 않습니다.

</details>
<details> 
<summary><h4>10. 모임 상세 조회 시 참가자 노출 정책</h4></summary>

**HOST가 조회할 경우**
- 모든 참가자 상태(ATTEND / LEFT / KICKED / BANNED) 확인 가능
- 탈퇴 시각(leftAt) 포함

**일반 사용자 또는 비로그인**
- ATTEND 상태 참가자만 노출
- 탈퇴·강퇴 정보는 노출되지 않음

</details>
<details>
<summary><h4>11. 모임 수정 제한 정책</h4></summary>

아래 경우에는 모임 수정이 불가능합니다.

- 모임이 삭제된 경우
- 모임 상태가 CANCELLED 또는 FINISHED인 경우

</details>
<details> <summary><h4>12. 모임 삭제 정책(Hard Delete)</h4></summary>

모임 삭제는 HOST만 가능합니다. 삭제 순서는 다음과 같습니다.

1. 참가자 정보 삭제
2. 태그 연결 삭제
3. 이미지 삭제 (variants → images)
4. 모임 엔티티 삭제
5. 트랜잭션 커밋 이후 이미지 파일(S3) 삭제

</details>
