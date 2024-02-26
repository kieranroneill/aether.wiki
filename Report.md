#### Table of contents

* [1. Introduction](#-1-introduction)
* [2. Approach](#-2-approach)
  - [2.1. Tech Stack](#21-tech-stack)
* [3. Outcomes](#-3-outcomes)
  - [3.1. What Went Well](#31-what-went-well)
  - [3.2. What Didn't Go As Planned](#32-what-didnt-go-as-planned)
* [4. Improvements](#-4-improvements)

# 1. Introduction

This technical challenge has been one of the most engaging challenges I have undertaken in a while. The implementation of a Merkle Tree is something that I have never done in practice, however, I have interacted with Merkle trees extensively through my experience on a current project of mine, Weaver; a decentralized AVM (Algorand Virtual Machine) bridge using state proofs.

<sup>[Back to top ^][table-of-contents]</sup>

# 2. Approach

## 2.1. Tech Stack

### Go + Echo Server

If I suddenly ran out of brain memory storage I had to dump all other programming languages and choose just one, I would choose Golang. Whenever I have free reign over a choice of building a server/CLI/tool, without constraints, I choose to use Golang. Golang's static typing, in my opinion, alleviates the need for extensive unit testing and its concurrency is just icing on the cake.

I new choice in this project is to use the web framework [Echo][echo]. I chose an opinionated framework because it can sometimes save time on boilerplate code it also gave me a chance to learn a new framework.

### Next.js Client

I have used [Next.js][nextjs] professionally for about two years and so I felt somewhat at home using it as the client. However, I am accustomed to v12, so I decided to dive into v14 to get to grips with all the new features, especially the new [App Router][app-router] feature.

### Chakra UI Kit 

[Chakra UI][chakra-ui] has been a long time favorite UI kit for me. Segun and his team do amazing work and I use it across multiple projects.

### SHA-256 Hashing Algorithm

The choice of using SHA-256 over SHA-512 merely came down to small character count. As a lot of this project is based on experimental and custom implementations, I wanted to balance between output being semi-human-readable and actually using a popular hashing algorithm.

<sup>[Back to top ^][table-of-contents]</sup>

# 3. Outcomes

## 3.1. What Went Well

* The Merkle Tree root and proof generation was fully implemented.
* The project was Dockerized.
* Semi-implemented a brand; there is a logo, a name and some limited theming (font choice and primary color).
* A CI/CD pipeline was setup that allows: pull request checks and a version releases based on commit messages (using the [commitlint][commitlint] convention).

<sup>[Back to top ^][table-of-contents]</sup>

## 3.2. What Didn't Go As Planned

* The Docker setup is for development only. While an attempt to create production-ready docker images was made, other aspects took priority.
* When uploading files, the files are empty.
* Merkle Tree root generation happens on the server only. However, the specs did mention that the client generates the Merkle Tree root, an oversight on my part, but can be implemented in the next iteration.
* A lot of time was wasted on getting Next.js internationalization. When I create new frontend-facing projects, I ensure several features are made necessary and one of those is internationalization. Next.js makes Internationalization a bit more cumbersome and I spent far to long trying to get this working. However, I abandoned it in favor of actually getting on with the implementation. 

<sup>[Back to top ^][table-of-contents]</sup>

# 4. Improvements

### Re-evaluate web framework

Echo serves its purpose well, but this decision came down to experimenting with a new framework. There are a plethora of web frameworks out there for Go
 
### Benchmark Merkle Tree algorithm

The Merkle Tree algorithm has unit tests, but as it is a custom implementation, the computational complexity has not been measured extensively. Adding more tests that use very large data sets would help highlight its un-optimization and would help develop the algorithm to be more optimized.

### End-to-end Tests

I am a big fan of e2e testing and, given more time, I would setup an e2e testing framework.

<sup>[Back to top ^][table-of-contents]</sup>

<!-- links -->
[app-router]: https://nextjs.org/docs/app
[chakra-ui]: https://chakra-ui.com/
[commitlint]: https://commitlint.js.org/
[echo]: https://echo.labstack.com/
[nextjs]: https://nextjs.org/
[table-of-contents]: #table-of-contents