<!DOCTYPE html>
<html>

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>The Game</title>
</head>

<body>
<button id="rock" onclick="rock()" type="button">Rock</button>
<br>
<button onclick="paper()" type="button">Paper</button>
<br>
<button onclick="scissors()" type="button">Scissors</button>

  <fieldset>
    <table>
    <thead>
  <legend style="text-align: center">Score-Board</legend>
    </thead>
    <tr><th>Match played:<th><td id="mtchpld">0</td></tr>
      <tr><th>Match won :</th><td id="mtchwn">0</td></tr>
      <tr>
      <th>Match loosen:</th>
      <td id="mtchlsn">0</td>
      </tr>
      
</table>
  </fieldset>
  

<script>
function rock(){

 let a=Math.random();
 let result='';
 setTimeout(()=>{
 if(a>0&&a<1/3){
   result='won';
  
   alert('You '+ result+''+'Computer choosed '+'scissors')
 }
  else if(a<2/3&&a>1/3){
    result='loose';
    alert('You '+ result+''+'Computer choosed paper')
  }
  else{alert('Its a tie'+'.'+'Computer also choosed rock.')};
  
},1000) } 
function paper(){

 let a=Math.random();
 let result='';
 setTimeout(()=>{
 if(a>0&&a<1/3){
   result='loose';
   alert('You '+ result+''+'Computer choosed '+'scissors');
 }
  else if(a<2/3&&a>1/3){
    result='Tie';
    alert(result)
  }
  else{
    result='won';
    alert('You '+''+result+''+'Computer choosed rock')};
  
},1000)}
function scissors(){

 let a=Math.random();
 let result='';
 setTimeout(()=>{
 if(a>0&&a<1/3){
   result='Tie';
   alert('Its'+ result+''+'Computer also choosed '+'scissors');
 }
  else if(a<2/3&&a>1/3){
    result='won';
    alert('You'+''+result+'.'+'Computer choosed paper')
  }
  else{
    result='loose';
    alert('You '+''+result+''+'Computer choosed rock')};
  
},1000)}
  
  
</script>
<style>

  button{
    background-image: "";
    width:128px;
    margin:15px;
    height:100px;
    background-color: seagreen;
    color: blanchedalmond;
    border-radius: 16px;
    
  }
  #rock{
    text-align: center;
    
  }
</style>




</body>

</html>