# oddball-code-challenge-repo-1756139849985-undefined-undefined

# Coding Challenge

## Problem Description
Hello, undefined! As a Fullstack Engineer at Wilcore, you will be responsible for developing and maintaining form-related services and features for VA.gov. In this coding challenge, you will create a simple form application using React for the front end and Ruby on Rails for the back end. Your task is to build a dynamic form that captures user data, validates it, and sends it to a REST API for processing. You will also create reusable components that align with the VA Design System.

## Requirements
- Create a React frontend that consists of a dynamic form allowing users to input their details (name, email, and a message).
- Implement validation for the form fields ensuring they are not empty and follow appropriate formats (e.g., email format).
- Build a Ruby on Rails backend that provides a REST API for saving the form data.
- The API should accept the data and return a success message upon successful submission.
- Ensure that the application adheres to accessibility standards and is responsive.
- Employ modern CI/CD practices using Git (please provide a brief description of your workflow).

## Technical Specifications
1. **Frontend Requirements**:
   - Use React to create the form with controlled components.
   - Implement state management to handle form data.
   - Use a library like `react-jsonschema-form` for dynamic forms if suitable.
   - Use CSS modules for styling to handle component-specific styles.

2. **Backend Requirements**:
   - Create a Ruby on Rails application with a single endpoint (`POST /api/form_submissions`) to handle form submissions.
   - Store the submissions in a database (SQLite is acceptable for this challenge).
   - Return a JSON response with a success message upon successful data storage.

3. **Bugs**: There are some intentional bugs in the starter files provided below that you will need to identify and fix during your challenge.

## Evaluation Criteria
- Correctness: Does the application function as expected?
- Code Quality: Is the code well-structured and maintainable?
- Accessibility: Does the form meet accessibility standards?
- Documentation: Are the setup instructions and API documented clearly?
- Bug Resolution: Were you able to identify and fix the bugs in the starter files?

## Submission Instructions
1. Clone the starter code repository from the provided link (insert link here).
2. Complete the challenge by fixing any bugs, fulfilling the requirements, and ensuring all components work seamlessly together.
3. Push your completed application to your own GitHub repository.
4. Provide a README file with instructions on how to run your application and any design considerations you made.
5. Submit the link to your GitHub repository for review.

## Starter Code Files

### 1. `frontend/src/Form.js`
```javascript
import React, { useState } from 'react';

const Form = () => {
    const [formData, setFormData] = useState({ name: '', email: '', message: '' });
    const [error, setError] = useState('');

    const handleChange = (e) => {
        setFormData({ ...formData, [e.target.name]: e.target.value });
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        if (!formData.name || !formData.email || !formData.message) {
            setError('All fields are required.');
            return;
        }

        const response = await fetch('/api/form_submissions', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(formData),
        });

        if (response.ok) {
            alert('Submission successful!');
        } else {
            alert('Submission failed.');
        }
    };

    return (
        <form onSubmit={handleSubmit}>
            <input type="text" name="name" onChange={handleChange} placeholder="Name" />
            <input type="email" name="email" onChange={handleChange} placeholder="Email" />
            <textarea name="message" onChange={handleChange} placeholder="Your message"></textarea>
            <button type="submit">Submit</button>
            {error && <div className="error">{error}</div>}
        </form>
    );
};

export default Form;
```

### 2. `backend/app/controllers/form_submissions_controller.rb`
```ruby
class FormSubmissionsController < ApplicationController
    def create
        submission = FormSubmission.new(submission_params)
        if submission.save
            render json: { message: 'Form submitted successfully!' }, status: :created
        else
            render json: { errors: submission.errors.full_messages }, status: :unprocessable_entity
        end
    end

    private

    def submission_params
        params.require(:form_submission).permit(:name, :email, :message)
    end
end
```

### 3. `backend/app/models/form_submission.rb`
```ruby
class FormSubmission < ApplicationRecord
    validates :name, presence: true
    validates :email, presence: true, format: { with: /\A[^@\s]+@[^@\s]+\z/ }
    validates :message, presence: true
end
```

### 4. `README.md` (for you to fill out)
```markdown
# Form Submission Application

## Setup Instructions
1. Clone this repository.
2. Navigate to the `backend` directory and run `bundle install` to install dependencies.
3. Migrate the database with `rails db:migrate`.
4. Start the Rails server with `rails server`.
5. Navigate to the `frontend` directory and run `npm install` to install dependencies.
6. Start the React application with `npm start`.

## Design Considerations
- [Your notes here]

## Bugs Found
- [Your notes on bugs you found]

```

Good luck with the challenge! We look forward to seeing your solution!