## post /meetings:
#### 1. add_meeting(name, organizator_id)
return meeting_id or -1 in case of error

## patch /meetings:
#### 1. meeting_add_start_time(meeting_id, start_time)
returns 0 as okay, -1 as error
#### 2. meeting_add_duration(meeting_id, duration)
returns 0 as okay, -1 as error
#### 3. metting_add_place(meeting_id, duration)
returns 0 as okay, -1 as error
## get /meetings/id:
#### 1.get_meeting_info(meeting_id)
returns ctructure
```
struct meeting:
id: string
name: string
organizator_id: int
start_time: datetime string format (20.07.2021,13:40)
duration: int
place: string
questions: [(q1, answer), (q2, answer), (q3, answer)...]
participants: [us1_id, us2_id, ...]
```
## post /participants:
#### 1. add_participant(meeting_id, user_id)
returns 0 as okay, -1 as error
## get /participants:
#### 1. get_meetings_by_user_id(user_id, organizator = 0)
returns list [(name, id), (name, id), ...]

oraganizator = 0 list as meetings where user is a participants
oragenizator = 1 list as meeting where user is an organizator
#### 2. get_participants(meeting_id)
return list of user_ids
## post /questions:
#### 1. add_question(meeting_id, question, options_list)
returns id, -1 as error
## get /questions/meeting_id:
#### 1. get_meeting_questions(meeting_id)
return array of question ids
## get /questions/id/options:
#### 1. get_options_list(question_id)
return option_list as array of strings
## get /questions/id/answers
##### 1. get_answers(question_id)
returns array as [(ans1, quantity), (ans2, quantity), ...]
## post /answers:
#### 1. add_answer(question_id, user_id, selected_option)
return 0 as okay, -1 as error
## patch /questions/id/selected_option:
#### 1. select_option(question_id, selected_option)
return 0 as okay, -1 as error
