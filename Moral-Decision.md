# **Description**

The moral system enhances gameplay by introducing ethical dilemmas that players must navigate, adding complexity and consequences to their actions. During the game, players encounter moral decisions presented by a mysterious character on-screen. These decisions are tracked through the **MoralDecision** class, which manages a list of decisions and updates the player's morality score based on their choices. For example, a player might be asked, “Add catnip to the meal for $10?”—tempting them to make an unethical choice for financial gain.

Each decision, represented by the **Decision** class, includes a statement, whether the decision is "good" or "bad," and the associated points, which affect the player's morality score. The player's decisions are stored and tracked, with the possibility to influence future gameplay. Decisions are evaluated as either **Yes**, **No**, or remain **Pending** until a choice is made, as represented by the **MoralEnum**.

When a decision is made, the system updates the current morality score, which reflects the cumulative result of the player's actions throughout the game. Players' choices not only impact immediate outcomes but also influence future levels, providing meaningful consequences to their actions.



# **UML**
UML diagram of MoralDecision.java, Decision.java, and MoralEnum.java

<img width="341" alt="Screenshot 2024-09-11 at 11 05 59 pm" src="https://github.com/user-attachments/assets/d4ad0625-d39b-41e4-9e85-274afba4dbbb">

