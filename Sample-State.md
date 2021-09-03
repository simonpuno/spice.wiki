```javascript
{
    entities: {
        businesses: {
            // More information displayed if user is viewing the businesess's page
            4: {
                id: 4,
                bizName: 'Shake Shack',
                rating: 5,
                type: 'Burgers',
                address: '123 Main St.',
                hours: '11AM - 11PM',
                description: 'Fast-food burger joint with greate fries and the legendary shack stack!'
            },
            10: {
                id: 10,
                bizName: 'Chipotle',
                rating: 3,
                type: 'Mexican',
            },
            14: {
                id: 14,
                bizName: "Phil's",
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
                userId: 2,
                businessId: 4
            },
            18: {
                id: 18,
                rating: 4,
                content: 'Great for a quick bite!',
                userId: 9,
                businessId: 4
            },
            20: {
                id: 20,
                rating: 5,
                content: 'So yummy.',
                userId: 11,
                businessId: 4
            }
        },
        users: {
            // will keep track of current user, and other users if current user is viewing another user's page
            2: {
                id: 2,
                email: 'DeepDishDiva@gmail.com',
                reviewIds: [3, 6, 12, 20]
            }
        },
    },
    session: {
        currentUserId: 2,
        modal: false
    },
    ui: { 
        filters: {
            bounds: {
                northEast: {lat: 0.0, lng: 0.0},
                southWest: {lat: 0.0, lng: 0.0}
            }
        }
    },
    errors: {
        login: ['Wrong username or password!']
    }
}
```