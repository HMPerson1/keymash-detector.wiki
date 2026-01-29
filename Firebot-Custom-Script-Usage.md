The custom script adds 2 new things to Firebot: an event filter and a replace variable

# Event Filter
Applies to "Chat Message (Twitch)" events

<img width="487" height="346" alt="image" src="https://github.com/user-attachments/assets/c9bd1d0d-125a-4c53-a6c6-048c43a1ff75" />
<br>
<img width="604" height="411" alt="image" src="https://github.com/user-attachments/assets/2a79a013-8d40-40e0-b44f-ae669c0c4987" />

## Configuration
<img width="610" height="227" alt="image" src="https://github.com/user-attachments/assets/ba47aba8-32ff-4523-b589-fc79699b6446" />

# Replace Variable
Available in anywhere replace variables are usable, including in "Set Output" effects and in the condition of "Conditional Effects" effects and "Switch Statement" effects

<img width="509" height="486" alt="image" src="https://github.com/user-attachments/assets/0528f6ca-b08a-4eca-8129-4b137f15f95b" />

In effects triggered by chat messages, you can compute\* the value that would be used by the "Has Keymash" event filter by using `$chatMessageTextOnly`:

```
$textKeymashScore[$chatMessageTextOnly]
```

<details>
<summary>*Details</summary>
You can replicate the computation exactly with this "Evaluate JavaScript" effect:

```js
const test_fragment_pj = t => Firebot.evaluateVariableExpression(`\$textKeymashScore[\$atob[${new TextEncoder().encode(t).toBase64()}]]`)

return (await Promise.all(
    metadata.eventData.chatMessage.parts
      .filter(p => p.type === 'text')
      .map(part => test_fragment_pj(part.text))))
  .reduce((acc, x) => Math.max(acc, JSON.parse(x) ?? -Infinity), -Infinity);
```
</details>