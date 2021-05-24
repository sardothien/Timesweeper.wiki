Level design and dialogue are saved and loaded from .txt files which are located in Resources/Levels directory.

**Level design**

It's located in levelx.txt. There's a separate file for each level.

In first line, there are two numbers - number of columns and number of rows in file.

Following rows are filled with different kinds of characters. Each character represents one kind of object that will be placed on the scene.


**Dialogues**

In levelx_dialogue.txt files are dialogues for each level.

In first line is number of rows in said file.

Following rows are in next format: _number # text_. Number represents speaker (0 - NPC, 1 - PlayerCharacter) or end of dialogue (2). Text in sentence or part of it that will be shown in a dialogue box on the scene.