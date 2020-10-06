## Sample State:

    session: {
              user_id: 1
              },
    entities: {
        users: {
                   1: {
                      id: 1,
                      username: justin.meyer,
                      email: justin.meyer@appacademy.io
                      }
               }
        decks: {
                   1: {
                      id: 1,
                      title: "Javascript",
                      timeStudied: 1500,
                      isMastered: false,
                      userId: 1
                      },
                   2: {
                      id: 2,
                      title: "Python",
                      timeStudied: 0,
                      isMastered: false,
                      userId: 1
                      },
                   3: {
                      id: 3,
                      title: "Docker",
                      timeStudied: 93500,
                      isMastered: true,
                      userId: 1
                      }
                   },
        flashcards: {
                   1: {
                      id: 1,
                      question: "What is Javascript?",
                      answer: "An object-oriented computer programming language commonly used to create interactive effects within web browsers.",
                      confidence: 3,
                      deckId: 1
                      },
                   2: {
                      id: 2,
                      question: "What is Python?",
                      answer: "A high-level general-purpose programming language.",
                      confidence: 1,
                      deckId: 2
                      },
                   3: {
                      id: 3,
                      question: "What is Docker?",
                      answer: "a set of products that use OS-level virtualization to deliver software in packages called containers.",
                      confidence: 2,
                      deckId: 3
                      }
                 },
            }