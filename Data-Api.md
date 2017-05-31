**http://localhost:9090/data-api/fillInTheBlankExercise**    
{  
	"text": "who is your fav player?",         
	"language": "EN_AU",  
	"difficultyLevel": "BEGINNER",  
	"mark": "4",  
	"startingPosition": "3"  
}

**http://localhost:9090/data-api/MCQExercise**   
{  
	"text": "what is mcq exercise?",  
	"language": "EN",  
	"difficultyLevel" : "EXPERT",  
	"mark": "10"    
}   

**http://localhost:9090/data-api/vocabularyExercise**   
{   
"text" : "new what is vocabulary?",   
"mark": "5",   
"difficultyLevel": "BEGINNER",   
"language": "EN",    
"copiedFromId" : 0,    
"mediaSet": [     
    "http://localhost:9090/data-api/media/10",    
    "http://localhost:9090/data-api/media/11"    
  ]   
}    

**http://localhost:9090/data-api/option-fillInTheBlank**  

{  
	"text" : "BLUE",  
	"startingPosition" : "8",  
	"exerciseId" : "12512",  
	"language": "EN_US"  
}



**http://localhost:9090/data-api/option-mcq**  

{  
	"text": "option1",  
	"exerciseId" : "12511",  
	"answer" : 0  
	
}  

**http://localhost:9090/data-api/option-vocabulary**    
{   
"text" : "vocab option 1",  
"mark": "5",   
"difficultyLevel": "BEGINNER",  
"language": "AR",   
"answer":0,   
"exerciseId" : "12534"   
}    

**http://localhost:9090/data-api/extra/exercise/copy**   
{  
	"id": "12534",  
	"ownerId": "0",     
        "mark" : "4"       
}  

http://localhost:9090/data-api/examparticipationexercise    
{    
	"examParticipationId" : "1289",   
	"examId" : "3423",    
	"exerciseId" : "2343",     
	"answer": "Here Goes some solution { \\"examples\\" :   \\"more examples\\" }",   
	"mark": "34"    
}     
http://localhost:9090/data-api/examparticipation     
{
	"examId": "12565",       
	"studentId": "5"      
}
http://192.168.31.80:9090/data-api/studymodule     
{
	"id":12497,    
	"text":"module 01",    
	"tag":"",     
	"type":"StudyModule",    
	"ownerId":4,     
	"translationId":0,    
	"visibility":"PUBLIC",    
	"language":"EN",     
	"contents":["http://192.168.31.80:9090/data-api/word/6","http://192.168.31.80:9090/data-api/word/7","http://192.168.31.80:9090/data-api/word/4"]      
	
}      

http://localhost:9090/data-api/exam/search/findExpiredExamsBetween?language=EN&date1=2017-10-15&date2=2017-10-26      