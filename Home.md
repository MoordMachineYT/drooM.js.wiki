# Documentation

This framework has been created to make coding easier and go faster. This is an example of a bot using drooM.js: 
`
const drooM = require("droom.js");
const path = require("path");
const client = new drooM("TOKEN", { getAllUsers: true }, {
  description: "A bot built with the drooM.js framework",
  owner: "USERID",
  helpCommand: true,
  evalCommand: true,
  prefix: ["<>"]
});
client.register(path.join(__dirname, "COMMANDPATH"), path.join(__dirname, "EVENTHANDLERPATH"));

client.addCommand("ping");

client.launch();
`