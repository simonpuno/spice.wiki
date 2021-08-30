```javascript
{
    entities: {
        businesses: {
            // More information displayed if user is viewing the businesess's page
            4: {
                id: 4,
                biz_name: 'Shake Shack',
                rating: 5,
                type: 'Burgers',
                address: '123 Main St.',
                hours: '11AM - 11PM',
                description: 'Fast-food burger joint with greate fries and the legendary shack stack!'
            },
            10: {
                id: 10,
                biz_name: 'Chipotle',
                rating: 3,
                type: 'Mexican',
            },
            14: {
                id: 14,
                biz_name: "Phil's",
                rating: 4,
                type: 'Coffee',
            }
        },
        reviews: {
            // Reviews of current business will show when viewing that business's page
            3: {
                id: 3,
                rating: 5,
                content: 'AMAZING food! Will definitely come back.',
                user_id: 2,
                business_id: 4
            },
            18: {
                id: 18,
                rating: 4,
                content: 'Great for a quick bite!',
                user_id: 9,
                business_id: 4
            },
            20: {
                id: 20,
                rating: 5,
                content: 'So yummy.',
                user_id: 11,
                business_id: 4
            }
        },
        users: {
            // will keep track of current user, and other users if current user is viewing another user's page
            2: {
                id: 2,
                username: 'DeepDishDiva'
            }
        },
        // will need some way to show all of a user's reviews when viewing their profile. Perhaps a joins table?
        userReviews: {
            1: {
                id: 1,
                rating: 1,
                content: 'Overcooked and dry chicken.',
                user_id: 2,
                business_id: 17
            },
            2: {
                id: 2,
                rating: 3,
                content: 'Satisfied with the service here.',
                user_id: 2,
                business_id: 29
            },
            3: {
                id: 3,
                rating: 5,
                content: 'AMAZING food! Will definitely come back.',
                user_id: 2,
                business_id: 4
            }
        }
    },
    session: {
        currentUserId: 2,
        modal: false
    },
    errors: {
        login: ['Wrong username or password!']
    }
}
```