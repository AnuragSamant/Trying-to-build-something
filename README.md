#**Project Documentation (The following data can contain old information or error's. It is not 100% accurate.)**
<br>
<br>
☆=> try block:

a) Ask if you want to train model again?
<br>
<br>
b) If yes ask for if you want to enter new data. Yes will open "data.txt" file and add new data to it. Then ask to increase iteration size. If yes change iteration size else use default 1500 size.
  
  • The function will work same for both condition just change of iteration.
<br>
<br>
c) If NO, Load the pre train data directly from training.json

<br>
<br>
☆=> Work flow of during all this:
<br>
<br>
a) If retrain is choosen and data is entered manually:

    • Opens "data.txt"
    
    • Check if iteration is updated or not.
    
    • If yes then use new size and call tokenize function with data in of "data.txt" else just use "data.txt" data with default iteration.

<br>
<br>
=> Tokenize function:
<br>
<br>
• Create a empty dictionary.
<br>
<br>
• Call word function:

    • Split the data into individual word.
     
    • Take each word encode it in utf-8 and convert it to list.
  
    • Add "</w>" to end of word. It act as a breakpoint for word to tell the word end here.
  
    • Convert each word to string.
  
    • It convert the result to different character Ex: Hello. It will become ["H","e","l","l","o"].
  
    • Convert the result to tuple. ("H","e"...)
  
    • Add the tuple to a dictionary the key is the tuple and in value it store it's count. If the word exist increase count.

• Create a empty tuple which only store unique character.

• Takes each key from dictionary and add them to the empty unique tuple.

• Create a "vocab" variable which store all the data into it as a list. The data is sorted in nature.

• Add "<unk>" to "vocab" index 0 so that it can be used in the unknown character classification.

• Create a "allmerge" list to save all combination.

• The loop start with size according to condition.

• Create a dictionary named "Frequency" to store count of each word appearence.

• Call a function called "frequency":

    =>This Function will use "word_dict" dictionary and update "Frequencies" dictionary overtime.
  
    => For each key and value in "worddict".
  
    => For range of each word count.
  
    => pair: Add i and i+1 index element together.
  
    => Save it to "frequencies" dictionary with count. Increase count if pair exist.
  
    => Repeat it untill it reach last character / len size.
  
• If "frequencies" variable is empty then break.

• Create a "newg" empty list.

• Call function named "pair" with "frequencies" dictionary and "newg" list:

    => "maxy": Stores highest value in "frequencies" values.
  
    => If frequencies max is less than 1 return.
  
    => Else create a "candidates" variable save keys with matching count of "max".
  
    => Sort the data in "candidates".
  
    => Add the data to "newg".(Only keys.)

• The "newg" contains data add the merges to "all_merge" list.

• Update "word_dict" variable by calling "merge" function:

    => This function use old "word_dict", use "newg[0]" keys and old "vocab" vocabulary.
  
    => Save the "newg" data into "first","second" variable.
  
    => If </w> is in "first" or "second" repelace it with " " and add both word as "first" + "second".
    
    => If the combination is not in "vocab" add it to "vocab".
  
    => Create a dictionary named "new_word_dict"
  
    => For key and value in "word_dict".
  
      • Create a empty list "new_word".
    
      • While i = 0 less than number of keys.
    
      • If the key[i] index is equal to "first" and key[i+1] index is equal to "second" while in the loop add the "combined" to "new_word". Increase i by 2.
    
      • Else add key[i] to "new_word" and i += 1
  
    => convert "new_word" to tuple.
  
    => "new_word_dict" key = tupled "new_word" and value = word count.
  
    => return "new_word_dict"

• After certain loop if all data is processed as required, "frequencies" become 0, no extra loop so on. Loop auto ends after required times.

• As loop end take the "vocab" and "all_merge" to a "training.json" file and save it there. This will work as training data.

• return "vocab" and "allmerge"

b) If instead of all this the retrain option is not chosen then it will directly load "training.json" file and fetch "vocab" and "all_merge".

<br>
<br>
☆=> Tokenizer part: In the previous part we fetched "vocab" and "all_merge". In tokenization part the vocab become "res" and "all_merge" become "amer".
<br>
<br>
=> It calls a "encoding" function with "res" and "amer".
<br>
<br>
• A empty dictionary called "deco" will be created.
<br>
<br>
• Calling "tokenid" function with "deco" and "res"
<br>
<br>
• Take each element in "res" and store them with sequential indexing from 0 to n. The data is stored as Key = Data, Value = Sequential number in "deco" dictionary.
<br>
<br>
• A variable "encode" is used to call "encode text" function with "amer", "res", "deco" and save result in "encode":

    • Take user input.
  
    • Split into words.
  
    • "encid": Empty list to save token ids.
  
    • For each word:
  
      => Use a dictionary "singled".
    
      => List word and encode.
    
      => Repeat "word_c" function process.
    
      => Save in "singled"
 
    • For i in "amer":
    
      => "Singled" = "merge" function with "singled", i, "res"
  
    • For key in "singles" as j:
    
      => For k in key:
      
        a) If k in "deco", "encid" append "deco[k]".
      
        b) else append("<unk>")
  
    • return "encid" # Tokenized form.

• print "encode".

• return "encode","deco".

<br>
<br>
<br>
<br>
☆=> Tokenizer record is saved into variable "dictio" as result.

<br>
<br>
<br>
<br>
☆=> A variable "res" is used to load data insted of "training.json".

<br>
<br>
<br>
<br>
☆=> Embedding the vocabulary ("res") into 2D matrix by calling function with "res" and saving in "eov" matrix.
<br>
<br>
• Create a empty list "embedding".
<br>
<br>
• Number of row in matrix = Number of words in vocabulary:

    • "ro" empty list to save each row 10 columns.
    
    • Number of column for each row = 10
      
      => "num" = Random number between 0 to 1.
      
      => Add the "num" to "ro".
    
    • Add all column together into "embedding" as column value for one row.

• return the whole vocabulary embedding.

<br>
<br>
☆=> Using Variable "eou" to save the embedding created for token created using user input. It is done using "user_e" function by using "code" all token id, with "eov".
<br>
<br>
• "ret_embed" : Empty list
<br>
<br>
• For i in token id:
 
    => "ret_embed" add "eov[i]" row.

• return "retembed".

# Changed 2 call of initial to 1
# Don't use row variable, res is enough

<br>
<br>
☆=> Creating a weight matrix using "weights" function and save result in "initial" variable.
<br>
<br>
• Empty list named "weight"
<br>
<br>
• Row (i) = Number of column in vocabulary.
<br>
<br>
• Empty list "col" to save weight of each row.
<br>
<br>
• Column (i) = Number of neuron point of output user want:
 
    => "ran_wei" = random weight -0.5 to 0.5.
   
    => Add to "col"

• Add whole "col" to "weight". 10 × 10 (Example) weight matrix is ready.

• return "weight".

<br>
<br>
☆=> A variable "sums" to call "sum_layer" function and save result in it. Function will use "eov" and "initial"
<br>
<br>
• "Sum_list" : Empty list
<br>
<br>
• "embed count" = len(eov) # Number of row / Number of time it need to perform the loop.
<br>
<br>
• while (tc = 0 < embedcount):
    
    • "col_count" : Empty list
    
    • for each number of neuron
    
      => "temp" = 0
    
      => for number of embedding / column in vocabulary
        
        a) "mult" = embedding * weight #Run each embed to each row weight.
      
        b) temp += mult.

    => col_count = Sum of that column "temp".

• Sum_list: add each colcount one by one.

• tc += 1

• return sum_list # Result of each column sum for each embedding.

<br>
<br>
☆=> Using ReLU to convert the sum of column neuron.
<br>
<br>
• Call "ReLU" function with "sums" store result in "relu" variable.
<br>
<br>
• "h_calc" : Empty list
<br>
<br>
• temp = number of neuron row.
<br>
<br>
• While (tc < temp):
  
    • "new" : Empty list
    
    • for i in range(10):
      
      => if calculated value > 0 keep it.
      
      => else turn it to 0.
    
      => Add these if and else result in "new".
  
    • Add changed value to "scale"
    
    • tc += 1

• return "h_calc"
