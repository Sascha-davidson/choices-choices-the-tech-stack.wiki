## Angular instaleren
Ik heb problemen met Angular instaleren omdat in de doc's en allemaal tutorial mensen een nieuwe Angular app aan maken. Dit is bij mij niet het geval, ik wil de app instaleren in mijn huidige map. De comands die ik moet uitvoeren aan de hand van de doc's is `npm install -g @angular/cli
` & `ng new my-app`. Nu heb je een nieuwe project genaamt my-app in mijn bestaande project. 

Mijn eerste oplosing was om geen nieuwe project naam te geven, met de comant `ng new`. Dit werkte niet, het vroeg eerste om of ik het project een naam wilde geven, ik dacht dat als ik het leeg laat het de huidige project pakt maar nee, ik krijg alleen error. 

Ik heb het opgelost door een map achteruit te gaan. Door `cd ../` te doen ga ik een map achteruit in mijn terminal. Nu maap ik een nieuwe app aan met de naam van de map waar ik in wil werken, dit is dan `ng new choices-choices-the-tech-stack`. Deze map bestaat al zo het plaatste alle angular installaties in deze map. Nu doe ik `cd` om vooruit te gaan en verder te werken in deze map met de terminal.

## component + routing
veel onderdelen worden aangemaakt in terminal. Ik gebruik de command `ng g c comonent-naam` om een nieuwe component te maken. Je heb 2 sorten components:
1 een page-component, dit is een component die je gebruikt als hele pagina. Ik heb home-component als landings pagina, daarnaast heb ik create-player-component en all-players-component. Angular heeft een `app-routing-module.ts` om de routing aan te geven. Voor Components is het niet nodig maar als je een component als pagina wilt gebruiken is het wel handig.

### component code
Component hebben 4 file die je kan bekijken en nodig hebt
naam.component.css
naam.component.html
naam.component.spec.ts
naam.component.ts

css : hier plaats je de css voor deze specifieke component
```js
P{
font-size: 20px;
}
```

Html : hier plaats je de html voor je component of page
```js
<p>create-player works!</p>
```

spec.ts : functies die je niet hoeft te veranderen, ik heb het ook niet hoeven veranderen
```js
import { ComponentFixture, TestBed } from '@angular/core/testing';

import { CreatePlayerComponent } from './create-player.component';

describe('CreatePlayerComponent', () => {
  let component: CreatePlayerComponent;
  let fixture: ComponentFixture<CreatePlayerComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [CreatePlayerComponent]
    });
    fixture = TestBed.createComponent(CreatePlayerComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});

```

ts : het exporteer file voor je component, hier hoef je ook niet in aan te passen
```js
import { Component } from '@angular/core';

@Component({
  selector: 'app-create-player',
  templateUrl: './create-player.component.html',
  styleUrls: ['./create-player.component.css']
})
export class CreatePlayerComponent {

}
```
Dit is alles dat nodig is om de component te laten werken en kunnen inplementeren op elke plek in je website.

### routing
