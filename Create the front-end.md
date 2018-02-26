This step is to guide you into creating the web page that's going
to consume the API we created in the previous step.

It will require you to install Node.js, which you can check out
how to [here](/ultimagriever/noders/wiki/Installation). Once
Node,js is installed, install `create-react-app` globally and
create the `serverless-tts-app` React app.

```bash
npm install -g create-react-app
create-react-app serverless-tts-app
cd serverless-tts-app
```

Inside `serverless-tts-app`, install the following libraries:

```bash
npm install reactstrap@next bootstrap node-sass axios react-select
```

Remove all files from the `src` folder (since we're not utilizing
any of them, we're creating the app from scratch) and create a
`styles` folder inside it.

```bash
rm -rf src/*
mkdir src/styles
nano src/styles/index.scss
```

```sass
@import "node_modules/bootstrap/scss/bootstrap";
```

Add a command to your `package.json` called `css:build` that
will compile your Sass sheets into CSS.

```bash
nano package.json
```

```json
{
  "scripts": {
    "css:build": "node-sass -r src/styles/index.scss src/styles/css/index.css",
    "build": "npm run css:build && react-scripts build"
  }
}
```

> Do not erase the rest of `package.json`, just add the above
scripts to the `scripts` object.

Create the `index.js` file that's going to be the entry point
of the app.

```bash
nano src/index.js
```

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import App from './components/App';

ReactDOM.render(
  <App />
, document.getElementById("root"));
```

In order for this to work, we also need to create the `App`
component. The `App` component is the component that will
show the posts with the MP3 file and it's there where you will
insert new posts.

```bash
mkdir src/components
nano src/components/App.js
```

```javascript
import React, { Component } from 'react';
import { Container, Table, Row, Col } from 'reactstrap';
import axios from 'axios';
import PostForm from './PostForm';

export default class App extends Component {
  state = {
    posts: []
  };

  async componentWillMount() {
    const { data: posts } = await axios.get('https://jdf85x3umd.execute-api.us-east-1.amazonaws.com/prod/getPosts?postId=*');

    this.setState({ posts });
  }

  createNewPost = async values => {
    await axios.post('https://jdf85x3umd.execute-api.us-east-1.amazonaws.com/prod/newPost', values);

    window.location.reload();
  }

  render() {
    return (
      <Container>
        <Row className="mb-2">
          <Col md="12">
            <h1>Serverless Text-to-Speech App</h1>
          </Col>
          <Col md="12">
            <p>
              This proof-of-concept is a simple app designed to take a block of text and transform it into lifelike speech.
              Currently, the languages supported are Danish, Dutch, English (Australian, British, Indian, American, Welsh),
              French, Canadian French, German, Icelandic, Italian, Japanese, Korean, Norwegian, Portuguese, Brazilian Portuguese,
              Romanian, Russian, Spanish (Castilian, American), Swedish, Turkish and Welsh.
            </p>
            <p>
              It was entirely built with <a href="https://aws.amazon.com">Amazon Web Services</a> such as API Gateway,
              DynamoDB, Lambda, SNS, Polly and S3.
            </p>
          </Col>
        </Row>
        <PostForm onSubmit={this.createNewPost} />
        <Table>
          <thead>
            <tr>
              <th>Status</th>
              <th>Voice</th>
              <th>Sound</th>
            </tr>
          </thead>
          <tbody>
          {
            this.state.posts.map(post => (
              <tr key={post.id}>
                <td>{post.status}</td>
                <td>{post.voice}</td>
                <td>
                  <audio controls>
                    <source src={post.url} type="audio/mpeg" />
                  </audio>
                </td>
              </tr>
            ))
          }
          </tbody>
        </Table>
      </Container>
    );
  }
}
```

The `App` component also imports a local `PostForm` component,
the component that, well, will accept the `voice` and `text`
needed to create a new post.

```bash
nano src/components/PostForm.js
```

```javascript
import React, { Component } from 'react';
import { Row, Col, Form, FormGroup, Label, Input, Button } from 'reactstrap';
import Select from 'react-select';
import 'react-select/dist/react-select.css';
import voices from './voices.json';

export default class PostForm extends Component {
  state = {
    voice: null,
    text: ''
  };

  handleChange = (name, value) => {
    this.setState({
      [name]: value
    });
  };

  render() {
    return (
      <Form>
        <Row className="mb-3">
          <Col md="12">
            <FormGroup>
              <Label for="voice">
                Voice
              </Label>
              <Select
                options={voices}
                searchable
                name="voice"
                onChange={(selected) => this.handleChange('voice', selected && selected.value)}
                value={this.state.voice}
              />
            </FormGroup>
          </Col>
          <Col md="12">
            <FormGroup>
              <Label for="text">
                Text
              </Label>
              <Input
                type="textarea"
                name="text"
                value={this.state.text}
                onChange={event => this.handleChange('text', event.target.value)}
              />
            </FormGroup>
          </Col>
          <Col md={{ size: '3', offset: '9' }} sm={{ size: '6', offset: '6' }}>
            <Button type="button" onClick={() => this.props.onSubmit(this.state)} color="primary">
              Add new post
            </Button>
          </Col>
        </Row>
      </Form>
    )
  }
}
```

> The `voices.json` file is too long for me to paste here,
but you can find it [here](https://raw.githubusercontent.com/ultimagriever/serverless-text-to-speech/master/frontend/src/components/voices.json).

Test the app with `npm run start`. If inclusion of new posts
is not working for you, it might mean that you need to enable
CORS on the `newPost` API Gateway endpoint. Head to the API
Gateway Console, select the `newPost` resource and, under the
Actions menu, select "Enable CORS". Leave everything as default
and save the changes. It is necessary to perform a new deploy
to the `prod` stage upon doing so.

To build the app in order to upload it to our `website` bucket,
run the following command:

```bash
npm run build
```

It will create a new `build` folder containing all the files
that we will upload to the `website` bucket. Inside the folder,
if you use the AWS Command Line Interface, you can run the
following command and it will upload all files to your `website`
bucket:

```bash
aws s3 sync ./ s3://<your-website-bucket> --acl public-read
```

If you don't, you might need to upload all files manually.
Do not forget to set all objects to be publicly readable
(or the app will break).

**Important:** do not forget to set up static website hosting
on your `website` bucket. When you do, always access your app
via the newly generated endpoint that basically consists of
`<bucket-name>.s3-website-<region>.amazonaws.com`.

### Section Summary

This section has covered:
* Creation of a React app
* Actual usage of API Gateway endpoints
* CORS setup on API Gateway
* S3 Website Hosting
