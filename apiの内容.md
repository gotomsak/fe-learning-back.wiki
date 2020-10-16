# apiとデータ


## 時間のレイアウト
- "2006-01-02 15:04:05"
## signup
- uri: /signup
- postするdata
  - email string
  - username string
  - password string

- response
  - okかerr

## signin
- uri: /signin
- postするdata
  - email string
  - password string

- response
  - sessionID string

## signout
- uri: /signout
- 削除するdata
  - sessionID

## getQuestionIds
- uri: /question_ids
- Postするdata
  - solved_ids list
  - question_ids list
  - sessionid
## getQuestion
- uri: /question?id=[questionID]
  - method: GET
- 取得できるdata
  - questionID uint
  - question string
  - qimg_path []string
  - ans_list []string
  - aimg_list []string
  - season string
  - question_num string
  - genre string

## checkAnswer
- uri: /check_answer
- Postするdata
  - question_id uint
  - user_id uint
  - other_focus_second uint
  - memo_log string
  - user_answer string
  - start_time
  - end_time
- responsedata
  - result string
  - answer string

## checkAnswerSection
- uri: /check_answer_section
- postするdata
  - start_time time
  - end_time time
  - other_focus_second uint
  - answer_result_ids []uint
  - user_id uint
  - correct_answer_number uint
- response 
  - ok sting

## saveQuestionnaire
- uri: save_questionnaire
- postするdata
  - concentration uint 1から10 //集中
  - while_doing bool　// ながら
  - cheating bool // カンニング
  - nonsense bool // デタラメ
  - user_id uint
  - answer_result_section_id uint

## initFrequency
- uri: init_frequency
- postするdata
  - user_id uint
  - max_blink_frequency
  - min_blink_frequency
  - max_face_move_frequency
  - min_face_move_frequency
