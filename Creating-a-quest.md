# Creating a quest

Before creating a quest, you must understand that dialogues and quests are very intertwined and need each other to work properly.

First of all, create a quest, which should be simple enough.
![image](https://github.com/user-attachments/assets/6f8ea4d2-22a0-407d-b37a-7b9dc8f85187)

After that, we have to make a dialogue for the NPC, or you can incorporate these next steps into an existing dialogue of your NPC.

## Give quest to player

Let's start by making a response. It should have quest Guid or ID filled in for the quest window to appear. Optionally, it should also have another dialogue to lead into to prevent UI from not updating properly.

![image](https://github.com/user-attachments/assets/466376ba-f87e-4329-8a5b-1312b81c111d)

This response **SHOULD** have this condition **AND** this reward, otherwise it won't work.

![image](https://github.com/user-attachments/assets/27f50976-7b0e-4c9c-b638-f42b4219dcf2)

## Remind player what to do

![image](https://github.com/user-attachments/assets/a5f885d3-d9d9-4e67-86ae-0ef544914e7a)

This one should not have quest as a preview.

Create this condition.

![image](https://github.com/user-attachments/assets/8d2b49b0-74aa-4813-8a64-69d768c58ae1)

That's pretty much it.

## Abandon quest via dialogue

Do same steps as in ["Remind player what to do"](https://github.com/iBowie/Asset-Editor-Community/wiki/Creating-a-quest#remind-player-what-to-do), but set the "Advance quest status" to checked.

![image](https://github.com/user-attachments/assets/7cdf1855-cdcf-4a6d-8eb8-c8f66ce73665)

![image](https://github.com/user-attachments/assets/e6b48728-a914-48eb-b03f-262382016383)

## Complete a quest

![image](https://github.com/user-attachments/assets/aafe7240-fb60-4ab2-a39a-16882766e6ea)

Add this condition to this response.

![image](https://github.com/user-attachments/assets/e19d762b-e0b0-4eb5-a1d6-a9512b7c52ec)

Also add a quest Guid or ID to the quest input field to make window with quest completion appear.

## Repeatable quest

To make a quest repeatable, you can do one of these actions (but don't do both):
* Duplicate a quest completed condition (first one grants rewards, second one resets quest state to uncompleted state)
![BowieD Unturned AssetEditor_px0dENlGok](https://github.com/user-attachments/assets/afb71b7c-5b2d-4d9b-8c19-0c367d2cb186)
* Add a flag reward to a response that sets flag with the same ID as the quest to value False (for boolean), or 0 (for number)
![image](https://github.com/user-attachments/assets/a0068c25-ec6b-4eb5-8d5a-0ec2b2ba5f5e)
