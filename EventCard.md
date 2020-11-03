import React from 'react';
import { makeStyles, useTheme } from '@material-ui/core/styles';
import Card from '@material-ui/core/Card';
import CardContent from '@material-ui/core/CardContent';
import CardMedia from '@material-ui/core/CardMedia';
import IconButton from '@material-ui/core/IconButton';
import Typography from '@material-ui/core/Typography';
import InstagramIcon from '@material-ui/icons/Instagram';

const useStyles = makeStyles((theme) => ({
  root: {
    display: 'flex',

    marginBottom: '10%',
  },
  details: {
    display: 'flex',
    flexDirection: 'column',
  },
  content: {
    flex: '2 0 auto',
  },
  cover: {
    width: 400,
  },
  controls: {
    display: 'flex',
    alignItems: 'center',
    paddingLeft: theme.spacing(1),
    paddingBottom: theme.spacing(1),
  },
  playIcon: {
    height: 38,
    width: 38,
  },
}));

const EventCard = () => {
  const classes = useStyles();
  const theme = useTheme();

  return (
<Card className={classes.root}>
      <div className={classes.details}>
        <CardContent className={classes.content}>
          <Typography component="h5" variant="h5">
            LovelyOcean
          </Typography>
          <Typography variant="subtitle1" color="textSecondary">
           10/13/2020
          </Typography>
          <Typography variant="subtitle1" color="textSecondary">
           7:00pm PST
          </Typography>
        </CardContent>
        <div className={classes.controls}>
          <InstagramIcon aria-label="previous">
          
          </InstagramIcon>
         
        </div>
      </div>
      <CardMedia
          component="img"
          alt="LovelyOcean"
          height="300"
          image="/images/artists/lovelyOceans.jpg"
          title="LovelyOcean"
          className={classes.cover}
        />
    </Card>

  );
};

export default EventCard;
