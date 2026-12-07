Under [[_ JavaScript]]

---
## Random
```
fetch("/topic")
	.then(x => doSomething(x));
```
je ekvivalentné ku

```
async function func(file) {
	let x = await fetch(file);
	doSomething(x);
}
```
s tým, že .then je flexibilnejšie.


Links to:
[[_UX - Používateľské rozhrania a používateľský zážitok]]