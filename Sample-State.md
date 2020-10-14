# Sample State

```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "first",
                email: "first@cool.com"
            },
            2: {
                id: 2,
                username: "second",
                email: "second@cool.com"
            },
            3: {
                id: 3,
                username: "third",
                email: "third@cool.com"
            }
        },
        recipes: {
            1: {
                id: 1,
                authorId: 1,
                favoritedId: 2,
                title: "pizza",
                description: "it's bread and cheese",
                directions: "do this then this then that"
            },
            2: {
                id: 2,
                authorId: 1,
                favoritedId: 3,
                title: "sourdough",
                description: "it's a bread",
                directions: "do this then this then that"
            },
            3: {
                id: 3,
                authorId: 3,
                favoritedId: 1,
                title: "pb&j",
                description: "the greatest breakfast",
                directions: "bread, toasted, pb&j, lathered, voila"
            }
        },
        recipeIngredients: {
            5: {
                id: 5,
                recipeId: 2,
                ingredientId: 6
            },
            7: {
                id: 7,
                recipeId: 3,
                ingredientId: 2
            },
            1: {
                id: 1,
                recipeId: 1,
                ingredientId: 10
            }
        },
        shoppingList: {
            1: {
                id: 1,
                ownerId: 1,
                quantity: 0.5
            },
            2: {
                id: 2,
                ownerId: 5,
                quantity: 2
            },
            3: {
                id: 3,
                ownerId: 6,
                quantity: 3
            }
        },
        shoppingListIngredients: {
            8: {
                id: 8,
                shoppingListId: 1,
                ingredientId: 3
            },
            9: {
                id: 9,
                shoppingListId: 1,
                ingredientId: 4
            },
            10: {
                id: 10,
                shoppingListId: 2,
                ingredientId: 5
            }
        },
        ingredients: {
            1: {
                id: 1,
                name: "Flour",
                quantityType: "Cups"
            },
            2: {
                id: 2,
                name: "Chicken Breast",
                quantityType: "Oz"
            },
            3: {
                id: 3,
                name: "Egg(M)",
                quantityType: "Medium"
            },
            4: {
                id: 4,
                name: "Egg(L)",
                quantityType: "Large"
            }
        },
        reviews: {
            1: {
                id: 1,
                recipeId: 7,
                reviewerId: 2,
                body: "So I tried to make this..."
            },
            2: {
                id: 2,
                recipeId: 4,
                reviewerId: 10,
                body: "Baaaaaaad..."
            },
            3: {
                id: 3,
                recipeId: 23,
                reviewerId: 5,
                body: "Came out..."
            }
        }
    },
    session: {
	currentUser: 1
    },
    ui: {
	modalOpen: true
    },
    errors: {
	userErrors: [],
	sessionErrors: [],
	postErrors: []
    }
}
```