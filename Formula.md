String line;
         
        int countWord = 0;
        int sentenceCount = 0;
        int characterCount = 0;
        int paragraphCount = 1;
        int whitespaceCount = 0;
        
        while((line = reader.readLine()) != null)
        {
            
            if(line.equals(""))
            {
                paragraphCount++;
            }
            if(!(line.equals("")))
            {
                 
                characterCount += line.length();

                String[] wordList = line.split("\\s+");
                 
                countWord += wordList.length;
                whitespaceCount += countWord -1;
                 
                
                String[] sentenceList = line.split("[!?.:]+");
                 
                sentenceCount += sentenceList.length;        
            }
                
               
                 