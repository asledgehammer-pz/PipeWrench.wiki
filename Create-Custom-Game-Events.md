# Example
```ts
import { triggerEvent } from 'PipeWrench';
import { EventEmitter } from 'PipeWrench-Events';

// Define/Export a listener type
export type MusicTrackUpdateListener = (
    track: string,
    volume: number
) => void;

// Create/Export the event
export const MusicTrackUpdateEvent = new EventEmitter<MusicTrackUpdateListener>('MusicTrackUpdate');

// Create an event listener
const onMusicTrackUpdate: MusicTrackUpdateListener = (track: string, volume: number) => {
    print(`Playing Track: ${track} (Volume: ${volume})`);
};

// Add event listener
MusicTrackUpdateEvent.addListener(onMusicTrackUpdate);

// Remove event listener
MusicTrackUpdateEvent.removeListener(onMusicTrackUpdate);

// Trigger the event
triggerEvent("MusicTrackUpdate", "track", 1.0);
```