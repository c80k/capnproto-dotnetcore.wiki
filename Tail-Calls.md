Tail calls are a distinctive Cap'n Proto feature, not found in any other RPC system known to the author (please tell me if you know one). A tail call saves on a network trip by answering a question with a counter-question. Let's take this human conversion for demonstrating the concept of a tail call:

> Alice: What time is it?
>
> Bob: What does your wristwatch display? Just look, don't tell.
>
> Bob: The answer to your question is the same like the answer to the question which i just asked you.

Needless to say: If this was a real human conversion, Bob would probably skip the last two sentences, relying on Alice's smartness. And still, poor Alice would probably feel stupid. Really, Bob should find a more charming way to resolve that situation. Luckily, machines are stupid and never feel embarrased. All of Bob's statements are indeed strictly required to disambiguate machine conversation: By saying _Just look, don't tell_, Bob indicates that he does not expect any answer to his question (instead, Alice shall answer it to herself). With the last, somehwat bloated sentence Bob establishes the logical relationship between Alice's question and his question. Finally the efficiency improvement of that conversion becomes obvious: Instead of waiting for Alice to answer his counter-question, and reflecting that answer back to her, Bob just totally played the ball to Alice.

