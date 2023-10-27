## Angular instaleren
Ik heb problemen met Angular instaleren omdat in de doc's en allemaal tutorial mensen een nieuwe Angular app aan maken. Dit is bij mij niet het geval, ik wil de app instaleren in mijn huidige map. De comands die ik moet uitvoeren aan de hand van de doc's is `npm install -g @angular/cli
` & `ng new my-app`. Nu heb je een nieuwe project genaamt my-app in mijn bestaande project. 

Mijn eerste oplosing was om geen nieuwe project naam te geven, met de comant `ng new`. Dit werkte niet, het vroeg eerste om of ik het project een naam wilde geven, ik dacht dat als ik het leeg laat het de huidige project pakt maar nee, ik krijg alleen error. 

Ik heb het opgelost door een map achteruit te gaan. Door `cd ../` te doen ga ik een map achteruit in mijn terminal. Nu maap ik een nieuwe app aan met de naam van de map waar ik in wil werken, dit is dan `ng new choices-choices-the-tech-stack`. Deze map bestaat al zo het plaatste alle angular installaties in deze map. Nu doe ik `cd` om vooruit te gaan en verder te werken in deze map met de terminal.