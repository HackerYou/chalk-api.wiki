###`/v1/exercise`
<strong>GET</strong> _Return all exercises_

Params | Value | Description
------ | ---- | ------
`token` : string | `token` | Token received from authentication.


app.get('/v1/exercise',api.exercise.getExercises);
app.post('/v1/exercise',api.exercise.createExercise);
app.get('/v1/exercise/:exerciseId',app.exercise.getExercise);
app.put('/v1/exercise/:exerciseId',app.exercise.updateExercise);
app.delete('/v1/exercise/:exerciseId',app.exercise.removeExercise);