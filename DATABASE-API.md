## meetings table
#### 1. add_meeting(name, administrator_username)
return meeting_id or -1 in case of error
#### 2. meeting_add_start_time(meeting_id, start_time)
returns 0 as okay, -1 as error
#### 3. meeting_add_duration(meeting_id, duration)
returns 0 as okay, -1 as error
#### 4. metting_add_place(meeting_id, duration)
returns 0 as okay, -1 as error
#### 5. get_meeting_info(meeting_id)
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
## participants table
#### 1. add_participant(meeting_id, user_username)
returns 0 as okay, -2 if participant already in meeting, -1 as error
#### 2. get_meetings_by_user_id(user_username, organizator = 0)
returns list [(name, id), (name, id), ...]

oraganizator = 0 list as meetings where user is a participants
oragenizator = 1 list as meeting where user is an organizator
#### 3. get_participants(meeting_id)
return list of user_ids
## questions table
#### 1. add_question(meeting_id, question, options_list)
returns id, -2 if this question was already added to this meeting, -1 as error
#### 2. get_meeting_questions(meeting_id)
return array of question ids
#### 3. get_options_list(question_id)
return option_list as array of strings
#### 4. select_option(question_id, selected_option)
return 0 as okay, -1 as error
## answers table
#### 1. get_answers(question_id)
returns array as [(ans1, quantity), (ans2, quantity), ...]
#### 2. add_answer(question_id, user_id, selected_option)
return 0 as okay, -1 as error
