```Je leert hoe je met CSS en client-side JS creatieve oplossing voor de interface kan ontwerpen en maken.```

***

## Definition of Done:
* Je hebt een creative-coding experiment ontworpen en gemaakt
* Je hebt in de wiki van de leertaak je proces gedocumenteerd
* Je hebt in de Readme van de leertaak de experimenten gepresenteerd



# 1. Analyseren:


<img width="1066" alt="Screenshot 2023-12-04 at 16 14 50" src="https://github.com/ArexanK/back-to-static-creative-coding/assets/94745953/861237d8-7963-4d00-8af5-5d3dee1d5741">


## Inspo: 

[Brad Frost ballen navbar](https://bradfrost.com)

[Jhey ballenbak codepen](https://codepen.io/jh3y/pens/public?cursor=ZD0xJm89MCZwPTEmdj02OTg3NjkwMA==)

## MoodBoard:

![55688F1E-D87B-4E38-B0C0-069E34B16DD0](https://github.com/ArexanK/back-to-static-creative-coding/assets/94745953/a9549be6-67dd-415b-8306-2bfd15ab9e1c)



# 2. Ontwerpen
## Sketches:

![1258A310-C5A2-47FC-B361-52148316ED82](https://github.com/ArexanK/back-to-static-creative-coding/assets/94745953/a70e88a6-484b-4301-a84e-9c89d8e8074f)


# 3. Bouwen
```js
 <div class="area">
        <ul class="bubbels">

            <li><NavLink href="/about" title="About"></NavLink></li>
            <li><BtnPrimary href="/becomeSponsor" title="Become sponsor"></BtnPrimary></li>
            <li><NavLink href="/about" title="About"></NavLink></li>
            <li><BtnPrimary href="/becomeSponsor" title="Become sponsor"></BtnPrimary></li>
            <li><NavLink href="/about" title="About"></NavLink></li>
            <li><BtnPrimary href="/becomeSponsor" title="Become sponsor"></BtnPrimary></li>
            <li><NavLink href="/about" title="About"></NavLink></li>
            <li><BtnPrimary href="/becomeSponsor" title="Become sponsor"></BtnPrimary></li>
            <li><NavLink href="/about" title="About"></NavLink></li>
            <li><BtnPrimary href="/becomeSponsor" title="Become sponsor"></BtnPrimary></li>
            <li><NavLink href="/about" title="About"></NavLink></li>
            <li><BtnPrimary href="/becomeSponsor" title="Become sponsor"></BtnPrimary></li>
            <li><NavLink href="/about" title="About"></NavLink></li>
            <li><NavLink href="/promise" title="Promise"></NavLink></li>
            <li><NavLink href="/about" title="About"></NavLink></li>
            <li><NavLink href="/promise" title="Promise"></NavLink></li>
        </ul>
    </div>

```

```js
.bubbels {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    overflow: hidden;
    list-style: none;
    padding: 0;
}

.bubbels li {
    position: absolute;
    display: inline-block;
    list-style: none;
    width: 100px;
    height: 100px;
    animation: animate 8s linear infinite;
    background-color: #ff65b7;
    bottom: -150px;
    border-radius: 50%;
    box-shadow: 0 0 10px rgba(255, 0, 150, 0.5);
    transform-origin: bottom center;
}

```

```js
@keyframes animate {
    0% {
        transform: translateY(0px) rotate(0deg);
        opacity: 1;
        border-radius: 50%;
    }

    50% {
        transform: translateY(-500px) rotate(320deg);
        opacity: 1;
        border-radius: 50%;
    }

    100% {
        transform: translateY(-1000px) rotate(720deg);
        opacity: 1;
        border-radius: 50%;
    }



```

# 4. Integreren
<img width="1249" alt="Screenshot 2023-12-08 at 11 28 02" src="https://github.com/ArexanK/back-to-static-creative-coding/assets/94745953/cbcd18c0-8cb3-49e1-ac08-0aac3efcbed4">
