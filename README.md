<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/skills-banner.png">
  <img src="./assets/skills-banner.gif" alt="Lucas Giménez, software developer in Corrientes, Argentina. A JavaScript editor types a skills array containing Node.js, SQL and Java.">
</picture>

# Lucas Benjamín Giménez

I'm a software developer from Corrientes, Argentina, with a University Technical Degree in Programming from Universidad Tecnológica Nacional (UTN). **Node.js is where I feel most at home.** I like working through what happens after someone presses Save, from validating the request to deciding which rows belong in a SQL transaction.

## What I do well

| Area | How I work |
| --- | --- |
| **Backend development** | I write asynchronous JavaScript in Node.js. I keep validation close to the input and handle errors where I can give the caller a useful response. |
| **Relational databases** | I model relationships with keys and constraints, write joins in PostgreSQL and MySQL, and use transactions when several changes need to succeed together. |
| **Object-oriented programming** | In Java and C#, I use classes to keep rules beside the data they protect. I like being able to tell from a method’s name what it changes. |
| **Web interfaces** | I use TypeScript, React and Next.js to connect an interface to its data. I pay attention to the loading, empty and error states a user actually sees. |

<details>
<summary><strong>Inside my toolkit</strong></summary>

- **Languages** · JavaScript, TypeScript, SQL, Java, C#, Python, PHP
- **Runtime and frameworks** · Node.js, Next.js, Astro, .NET
- **Data stores** · PostgreSQL, MySQL, MongoDB, Firebase Realtime Database
- **Tools and practices** · Git, GitHub, Vitest, AI-assisted development

</details>

<details>
<summary><strong>A small Node.js + SQL example</strong></summary>

When I fetch a page of records, I want a predictable order even when two rows share a timestamp. Here the ID breaks the tie, and the query takes its values as parameters.

~~~js
async function recentOrders(db, customerId) {
  const { rows } = await db.query(
    `SELECT id, created_at, total
       FROM orders
      WHERE customer_id = $1
      ORDER BY created_at DESC, id DESC
      LIMIT $2`,
    [customerId, 10]
  );

  return rows;
}
~~~

</details>

## GitHub at a glance

![Primary languages across eight public repositories on December 6, 2026. CSS in three, C sharp in two, JavaScript in two, and TypeScript in one.](./assets/language-mix.png)

Each repository counts once, using GitHub’s primary language label. This snapshot covers my public, non-fork repositories with an identified language. [Browse my repositories ↗](https://github.com/gimenezl?tab=repositories)

**Languages I speak** · Spanish (native), English (advanced), Portuguese (basic)  
**Get in touch** · [Email me](mailto:lucasbgimenez123@gmail.com)
